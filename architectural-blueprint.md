# Next.js TypeScript Note-Taking App - Architectural Blueprint

## Overview

This comprehensive architectural guide provides a learning-oriented approach to building a full-featured note-taking web application using Next.js 14 with TypeScript, following a progressive enhancement strategy from frontend-only to full-stack implementation.

## Table of Contents

1. [Phase 1: Project Foundation & Setup](#phase-1-project-foundation--setup)
2. [Phase 2: TypeScript Architecture & Type System Design](#phase-2-typescript-architecture--type-system-design)
3. [Phase 3: Component Architecture & Design System](#phase-3-component-architecture--design-system)
4. [Phase 4: State Management & Data Flow Design](#phase-4-state-management--data-flow-design)
5. [Phase 5: Core CRUD Operations & Local Storage](#phase-5-core-crud-operations--local-storage)
6. [Phase 6: Advanced Features](#phase-6-advanced-features-search-filtering-tags)
7. [Phase 7: Theming System & Responsive Design](#phase-7-theming-system--responsive-design)
8. [Phase 8: Accessibility & Keyboard Navigation](#phase-8-accessibility--keyboard-navigation)
9. [Phase 9: Performance Optimization & Testing](#phase-9-performance-optimization--testing)
10. [Phase 10: Full-Stack Migration Strategy](#phase-10-full-stack-migration-strategy)
11. [Phase 11: Authentication Architecture](#phase-11-authentication-architecture)
12. [Phase 12: Deployment & Production Considerations](#phase-12-deployment--production-considerations)

---

## Phase 1: Project Foundation & Setup

### Next.js Project Structure

Understanding Next.js 14 with App Router architecture:

```
prime-notes/
├── app/                    # App Router (Next.js 14)
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout component
│   ├── page.tsx          # Home page
│   ├── notes/            # Notes-related pages
│   │   ├── page.tsx      # Notes listing
│   │   ├── [id]/         # Dynamic note routes
│   │   │   └── page.tsx  # Individual note page
│   │   └── new/          # Create new note
│   │       └── page.tsx
│   └── api/              # API routes (for future backend)
│       └── notes/
├── components/           # Reusable UI components
│   ├── ui/              # Basic UI components
│   ├── forms/           # Form components
│   ├── layout/          # Layout components
│   └── features/        # Feature-specific components
├── lib/                 # Utility functions and configurations
│   ├── types/           # TypeScript type definitions
│   ├── utils/           # Utility functions
│   ├── storage/         # Local storage utilities
│   ├── validation/      # Form validation schemas
│   └── constants/       # Application constants
├── hooks/               # Custom React hooks
├── stores/              # State management (Zustand/Context)
├── styles/              # Additional styling files
└── public/              # Static assets
```

### Key Architectural Decisions

**Why App Router over Pages Router?**
- Better TypeScript integration with automatic type inference
- Improved performance with React Server Components
- More intuitive file-based routing
- Built-in loading and error boundaries
- Future-proof for Next.js development

**Development Dependencies Setup:**
```bash
npx create-next-app@latest prime-notes --typescript --tailwind --eslint --app
cd prime-notes
npm install @types/node @types/react @types/react-dom
npm install -D @typescript-eslint/eslint-plugin @typescript-eslint/parser
```

**Essential Additional Packages:**
```bash
# UI and Styling
npm install clsx tailwind-merge lucide-react

# Form Handling and Validation
npm install react-hook-form @hookform/resolvers zod

# State Management (choose one initially)
npm install zustand
# OR
npm install @tanstack/react-query

# Date Manipulation
npm install date-fns

# Development Tools
npm install -D prettier eslint-config-prettier
```

### TypeScript Configuration Strategy

**tsconfig.json optimizations for learning:**
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "paths": {
      "@/*": ["./src/*"],
      "@/components/*": ["./components/*"],
      "@/lib/*": ["./lib/*"],
      "@/hooks/*": ["./hooks/*"],
      "@/types/*": ["./lib/types/*"]
    }
  }
}
```

**Learning Focus:** These strict settings help you learn TypeScript's type system more effectively by catching potential issues early.

---

## Phase 2: TypeScript Architecture & Type System Design

### Core Domain Types

Understanding domain-driven type design:

```typescript
// lib/types/note.ts
export interface Note {
  readonly id: string;
  title: string;
  content: string;
  tags: readonly string[];
  createdAt: Date;
  updatedAt: Date;
  isArchived: boolean;
  metadata: NoteMetadata;
}

export interface NoteMetadata {
  wordCount: number;
  readingTime: number;
  lastEditedBy?: string; // For future multi-user support
}

// Discriminated unions for different note states
export type NoteStatus = 
  | { type: 'active'; note: Note }
  | { type: 'archived'; note: Note; archivedAt: Date }
  | { type: 'draft'; note: Partial<Note> & Pick<Note, 'id'> };

// Form-specific types
export interface CreateNoteInput {
  title: string;
  content: string;
  tags: string[];
}

export interface UpdateNoteInput extends Partial<CreateNoteInput> {
  id: string;
}
```

### Advanced TypeScript Patterns for React

**Generic Component Props:**
```typescript
// components/ui/Button.tsx
interface BaseButtonProps {
  variant?: 'primary' | 'secondary' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
  isLoading?: boolean;
}

// Polymorphic button component
export type ButtonProps<T extends React.ElementType = 'button'> = {
  as?: T;
} & BaseButtonProps & 
  Omit<React.ComponentPropsWithoutRef<T>, keyof BaseButtonProps>;

export function Button<T extends React.ElementType = 'button'>({
  as,
  variant = 'primary',
  size = 'md',
  isLoading = false,
  className,
  children,
  ...props
}: ButtonProps<T>) {
  const Component = as || 'button';
  // Implementation...
}
```

**Learning Focus:** This pattern allows your Button to work as any HTML element while maintaining full TypeScript safety.

### State Management Type Patterns

**Zustand Store with TypeScript:**
```typescript
// stores/notesStore.ts
interface NotesState {
  notes: Note[];
  selectedNote: Note | null;
  isLoading: boolean;
  error: string | null;
  
  // Actions
  createNote: (input: CreateNoteInput) => Promise<void>;
  updateNote: (input: UpdateNoteInput) => Promise<void>;
  deleteNote: (id: string) => Promise<void>;
  selectNote: (note: Note | null) => void;
  
  // Computed properties
  activeNotes: Note[];
  archivedNotes: Note[];
  tagCounts: Record<string, number>;
}

const useNotesStore = create<NotesState>()((set, get) => ({
  // Implementation...
}));
```

**Learning Focus:** This approach provides full type safety for your global state while maintaining good separation of concerns.

### Error Handling Types

```typescript
// lib/types/errors.ts
export type AppError = 
  | { type: 'ValidationError'; message: string; field?: string }
  | { type: 'StorageError'; message: string; operation: 'read' | 'write' | 'delete' }
  | { type: 'NetworkError'; message: string; statusCode?: number }
  | { type: 'UnknownError'; message: string };

export type Result<T, E = AppError> = 
  | { success: true; data: T }
  | { success: false; error: E };
```

**Learning Focus:** Using discriminated unions for error handling provides type-safe error management throughout your application.

---

## Phase 3: Component Architecture & Design System

### Component Hierarchy Strategy

```mermaid
graph TD
    A[App Layout] --> B[Header]
    A --> C[Main Content]
    A --> D[Sidebar]
    
    B --> E[Logo]
    B --> F[Theme Toggle]
    B --> G[Search Bar]
    
    C --> H[Notes List]
    C --> I[Note Editor]
    
    H --> J[Note Card]
    H --> K[Filter Controls]
    
    D --> L[Tag Filter]
    D --> M[Archive Toggle]
    D --> N[Create Note Button]
```

### Atomic Design with TypeScript

**Base UI Components (Atoms):**
```typescript
// components/ui/Input.tsx
export interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label?: string;
  error?: string;
  helperText?: string;
}

export const Input = React.forwardRef<HTMLInputElement, InputProps>(
  ({ label, error, helperText, className, ...props }, ref) => {
    return (
      <div className="space-y-1">
        {label && (
          <label className="block text-sm font-medium">
            {label}
          </label>
        )}
        <input
          ref={ref}
          className={cn(
            "flex h-10 w-full rounded-md border px-3 py-2",
            error 
              ? "border-red-500 focus:ring-red-500" 
              : "border-gray-300 focus:ring-blue-500",
            className
          )}
          {...props}
        />
        {error && <p className="text-sm text-red-600">{error}</p>}
        {helperText && !error && (
          <p className="text-sm text-gray-500">{helperText}</p>
        )}
      </div>
    );
  }
);
```

**Compound Components Pattern:**
```typescript
// components/features/NoteEditor/index.tsx
interface NoteEditorProps {
  note?: Note;
  onSave: (note: CreateNoteInput | UpdateNoteInput) => void;
  onCancel: () => void;
}

interface NoteEditorComposition {
  Header: typeof NoteEditorHeader;
  Content: typeof NoteEditorContent;
  TagsInput: typeof NoteEditorTagsInput;
  Actions: typeof NoteEditorActions;
}

export const NoteEditor: React.FC<NoteEditorProps> & NoteEditorComposition = ({
  children,
  ...props
}) => {
  return (
    <form className="space-y-6">
      {children}
    </form>
  );
};

NoteEditor.Header = NoteEditorHeader;
NoteEditor.Content = NoteEditorContent;
NoteEditor.TagsInput = NoteEditorTagsInput;
NoteEditor.Actions = NoteEditorActions;
```

**Learning Focus:** Compound components provide flexible, reusable interfaces while maintaining strong TypeScript typing.

### Custom Hooks Architecture

**Data Fetching Hook:**
```typescript
// hooks/useNotes.ts
interface UseNotesOptions {
  searchTerm?: string;
  selectedTags?: string[];
  includeArchived?: boolean;
}

export function useNotes(options: UseNotesOptions = {}) {
  const [notes, setNotes] = useState<Note[]>([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<AppError | null>(null);

  // Computed values
  const filteredNotes = useMemo(() => {
    return notes.filter(note => {
      const matchesSearch = !options.searchTerm || 
        note.title.toLowerCase().includes(options.searchTerm.toLowerCase()) ||
        note.content.toLowerCase().includes(options.searchTerm.toLowerCase());
      
      const matchesTags = !options.selectedTags?.length || 
        options.selectedTags.every(tag => note.tags.includes(tag));
      
      const matchesArchived = options.includeArchived || !note.isArchived;
      
      return matchesSearch && matchesTags && matchesArchived;
    });
  }, [notes, options.searchTerm, options.selectedTags, options.includeArchived]);

  return {
    notes: filteredNotes,
    isLoading,
    error,
    refetch: () => {/* Implementation */}
  };
}
```

**Learning Focus:** Custom hooks encapsulate complex logic while providing clean, typed interfaces to components.

---

## Phase 4: State Management & Data Flow Design

### State Architecture Decision Matrix

| Concern | Local State | Context | Zustand | React Query |
|---------|-------------|---------|---------|-------------|
| Component-specific UI | ✅ | ❌ | ❌ | ❌ |
| Theme preferences | ❌ | ✅ | ✅ | ❌ |
| Notes CRUD operations | ❌ | ❌ | ✅ | ✅ |
| Server synchronization | ❌ | ❌ | ❌ | ✅ |

### Zustand Implementation Strategy

```typescript
// stores/notesStore.ts
interface NotesSlice {
  notes: Note[];
  selectedNoteId: string | null;
  
  // Actions
  addNote: (note: Note) => void;
  updateNote: (id: string, updates: Partial<Note>) => void;
  deleteNote: (id: string) => void;
  selectNote: (id: string | null) => void;
}

interface UISlice {
  sidebarOpen: boolean;
  currentView: 'list' | 'editor';
  
  // Actions
  toggleSidebar: () => void;
  setView: (view: 'list' | 'editor') => void;
}

// Store composition
const useAppStore = create<NotesSlice & UISlice>()(
  devtools(
    persist(
      (set, get) => ({
        // NotesSlice implementation
        notes: [],
        selectedNoteId: null,
        
        addNote: (note) => set(
          (state) => ({ notes: [...state.notes, note] }),
          false,
          'addNote'
        ),
        
        updateNote: (id, updates) => set(
          (state) => ({
            notes: state.notes.map(note => 
              note.id === id ? { ...note, ...updates } : note
            )
          }),
          false,
          'updateNote'
        ),
        
        // UISlice implementation
        sidebarOpen: true,
        currentView: 'list',
        
        toggleSidebar: () => set(
          (state) => ({ sidebarOpen: !state.sidebarOpen }),
          false,
          'toggleSidebar'
        ),
      }),
      {
        name: 'notes-storage',
        partialize: (state) => ({ 
          notes: state.notes,
          // Don't persist UI state
        }),
      }
    )
  )
);
```

**Learning Focus:** This approach separates concerns while maintaining a single source of truth. The `partialize` function demonstrates how to control what gets persisted.

### Data Flow Patterns

**Optimistic Updates Pattern:**
```typescript
// hooks/useOptimisticNotes.ts
export function useOptimisticNotes() {
  const { notes, updateNote } = useAppStore();
  const [optimisticNotes, setOptimisticNotes] = useState(notes);

  const optimisticUpdate = useCallback(async (
    id: string, 
    updates: Partial<Note>
  ) => {
    // Optimistically update UI
    setOptimisticNotes(prev => 
      prev.map(note => note.id === id ? { ...note, ...updates } : note)
    );

    try {
      // Actual update
      await updateNote(id, updates);
      // Sync optimistic state with real state
      setOptimisticNotes(useAppStore.getState().notes);
    } catch (error) {
      // Revert optimistic update on error
      setOptimisticNotes(useAppStore.getState().notes);
      throw error;
    }
  }, [updateNote]);

  return { notes: optimisticNotes, optimisticUpdate };
}
```

**Learning Focus:** Optimistic updates provide immediate feedback while handling potential failures gracefully.

---

## Phase 5: Core CRUD Operations & Local Storage

### Local Storage Abstraction Layer

```typescript
// lib/storage/localStorage.ts
class LocalStorageService<T> {
  constructor(private key: string) {}

  async get(): Promise<T[]> {
    try {
      const data = localStorage.getItem(this.key);
      return data ? JSON.parse(data) : [];
    } catch (error) {
      console.error(`Error reading from localStorage:`, error);
      return [];
    }
  }

  async set(data: T[]): Promise<void> {
    try {
      localStorage.setItem(this.key, JSON.stringify(data));
    } catch (error) {
      console.error(`Error writing to localStorage:`, error);
      throw new Error('Failed to save data');
    }
  }

  async add(item: T): Promise<T> {
    const items = await this.get();
    const newItems = [...items, item];
    await this.set(newItems);
    return item;
  }

  async update(predicate: (item: T) => boolean, updates: Partial<T>): Promise<T | null> {
    const items = await this.get();
    const index = items.findIndex(predicate);
    
    if (index === -1) return null;
    
    const updatedItem = { ...items[index], ...updates };
    const newItems = [...items];
    newItems[index] = updatedItem;
    
    await this.set(newItems);
    return updatedItem;
  }

  async delete(predicate: (item: T) => boolean): Promise<boolean> {
    const items = await this.get();
    const filteredItems = items.filter(item => !predicate(item));
    
    if (filteredItems.length === items.length) return false;
    
    await this.set(filteredItems);
    return true;
  }
}

export const notesStorage = new LocalStorageService<Note>('prime-notes');
```

**Learning Focus:** This abstraction provides a consistent API that can later be replaced with actual API calls without changing component code.

### Repository Pattern Implementation

```typescript
// lib/repositories/notesRepository.ts
export interface NotesRepository {
  findAll(options?: FindNotesOptions): Promise<Note[]>;
  findById(id: string): Promise<Note | null>;
  create(input: CreateNoteInput): Promise<Note>;
  update(id: string, input: UpdateNoteInput): Promise<Note>;
  delete(id: string): Promise<boolean>;
}

interface FindNotesOptions {
  searchTerm?: string;
  tags?: string[];
  includeArchived?: boolean;
}

class LocalNotesRepository implements NotesRepository {
  constructor(private storage: LocalStorageService<Note>) {}

  async findAll(options: FindNotesOptions = {}): Promise<Note[]> {
    const notes = await this.storage.get();
    
    return notes.filter(note => {
      if (!options.includeArchived && note.isArchived) return false;
      
      if (options.searchTerm) {
        const searchTerm = options.searchTerm.toLowerCase();
        const matchesTitle = note.title.toLowerCase().includes(searchTerm);
        const matchesContent = note.content.toLowerCase().includes(searchTerm);
        const matchesTags = note.tags.some(tag => 
          tag.toLowerCase().includes(searchTerm)
        );
        
        if (!matchesTitle && !matchesContent && !matchesTags) return false;
      }
      
      if (options.tags?.length) {
        const hasRequiredTags = options.tags.every(tag => 
          note.tags.includes(tag)
        );
        if (!hasRequiredTags) return false;
      }
      
      return true;
    });
  }

  async create(input: CreateNoteInput): Promise<Note> {
    const note: Note = {
      id: crypto.randomUUID(),
      ...input,
      createdAt: new Date(),
      updatedAt: new Date(),
      isArchived: false,
      metadata: {
        wordCount: input.content.split(/\s+/).length,
        readingTime: Math.ceil(input.content.split(/\s+/).length / 200), // 200 WPM average
      }
    };

    return await this.storage.add(note);
  }

  async update(id: string, input: UpdateNoteInput): Promise<Note> {
    const updatedNote = await this.storage.update(
      note => note.id === id,
      {
        ...input,
        updatedAt: new Date(),
        metadata: input.content ? {
          wordCount: input.content.split(/\s+/).length,
          readingTime: Math.ceil(input.content.split(/\s+/).length / 200),
        } : undefined
      }
    );

    if (!updatedNote) {
      throw new Error(`Note with id ${id} not found`);
    }

    return updatedNote;
  }

  // ... other methods
}

export const notesRepository = new LocalNotesRepository(notesStorage);
```

**Learning Focus:** The repository pattern provides a clean interface for data operations and makes testing easier by allowing mock implementations.

### Form Handling with React Hook Form & Zod

```typescript
// lib/validation/noteSchema.ts
import { z } from 'zod';

export const createNoteSchema = z.object({
  title: z.string()
    .min(1, 'Title is required')
    .max(100, 'Title must be less than 100 characters'),
  content: z.string()
    .min(1, 'Content is required'),
  tags: z.array(z.string())
    .max(10, 'Maximum 10 tags allowed')
    .default([])
});

export const updateNoteSchema = createNoteSchema.partial();

export type CreateNoteFormData = z.infer<typeof createNoteSchema>;
export type UpdateNoteFormData = z.infer<typeof updateNoteSchema>;
```

```typescript
// components/forms/NoteForm.tsx
interface NoteFormProps {
  note?: Note;
  onSubmit: (data: CreateNoteFormData | UpdateNoteFormData) => void;
  onCancel: () => void;
}

export function NoteForm({ note, onSubmit, onCancel }: NoteFormProps) {
  const isEditing = Boolean(note);
  const schema = isEditing ? updateNoteSchema : createNoteSchema;
  
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
    watch,
    setValue
  } = useForm<CreateNoteFormData>({
    resolver: zodResolver(schema),
    defaultValues: note ? {
      title: note.title,
      content: note.content,
      tags: note.tags
    } : {
      title: '',
      content: '',
      tags: []
    }
  });

  const watchedContent = watch('content');
  const wordCount = useMemo(() => 
    watchedContent ? watchedContent.split(/\s+/).length : 0,
    [watchedContent]
  );

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-6">
      <Input
        {...register('title')}
        label="Title"
        error={errors.title?.message}
        placeholder="Enter note title..."
      />
      
      <div>
        <label className="block text-sm font-medium mb-2">Content</label>
        <textarea
          {...register('content')}
          rows={10}
          className="w-full p-3 border rounded-md"
          placeholder="Start writing your note..."
        />
        {errors.content && (
          <p className="text-red-600 text-sm mt-1">{errors.content.message}</p>
        )}
        <p className="text-gray-500 text-sm mt-1">{wordCount} words</p>
      </div>

      <TagsInput
        value={watch('tags')}
        onChange={(tags) => setValue('tags', tags)}
        error={errors.tags?.message}
      />

      <div className="flex gap-3">
        <Button type="submit" isLoading={isSubmitting}>
          {isEditing ? 'Update Note' : 'Create Note'}
        </Button>
        <Button type="button" variant="ghost" onClick={onCancel}>
          Cancel
        </Button>
      </div>
    </form>
  );
}
```

**Learning Focus:** This approach combines TypeScript's type safety with runtime validation, providing excellent developer experience and user feedback.

---

## Phase 6: Advanced Features (Search, Filtering, Tags)

### Search Implementation Strategy

```typescript
// lib/utils/search.ts
export interface SearchOptions {
  searchTerm: string;
  fields: Array<keyof Note>;
  fuzzy?: boolean;
  caseSensitive?: boolean;
}

export class NoteSearcher {
  private static normalizeText(text: string, caseSensitive = false): string {
    return caseSensitive ? text : text.toLowerCase();
  }

  static search(notes: Note[], options: SearchOptions): Note[] {
    const { searchTerm, fields, fuzzy = false, caseSensitive = false } = options;
    
    if (!searchTerm.trim()) return notes;
    
    const normalizedSearch = this.normalizeText(searchTerm, caseSensitive);
    
    return notes.filter(note => {
      return fields.some(field => {
        const fieldValue = note[field];
        
        if (Array.isArray(fieldValue)) {
          return fieldValue.some(item => 
            this.normalizeText(String(item), caseSensitive)
              .includes(normalizedSearch)
          );
        }
        
        const normalizedField = this.normalizeText(String(fieldValue), caseSensitive);
        
        if (fuzzy) {
          return this.fuzzyMatch(normalizedField, normalizedSearch);
        }
        
        return normalizedField.includes(normalizedSearch);
      });
    });
  }

  private static fuzzyMatch(text: string, pattern: string): boolean {
    let patternIndex = 0;
    let textIndex = 0;
    
    while (patternIndex < pattern.length && textIndex < text.length) {
      if (pattern[patternIndex] === text[textIndex]) {
        patternIndex++;
      }
      textIndex++;
    }
    
    return patternIndex === pattern.length;
  }

  static highlightMatches(text: string, searchTerm: string): string {
    if (!searchTerm.trim()) return text;
    
    const regex = new RegExp(`(${searchTerm})`, 'gi');
    return text.replace(regex, '<mark>$1</mark>');
  }
}
```

**Learning Focus:** This search implementation demonstrates advanced TypeScript features like generic constraints and utility types.

### Advanced Filtering Hook

```typescript
// hooks/useNoteFilters.ts
interface FilterState {
  searchTerm: string;
  selectedTags: string[];
  dateRange: { start: Date | null; end: Date | null };
  sortBy: 'title' | 'createdAt' | 'updatedAt';
  sortOrder: 'asc' | 'desc';
  includeArchived: boolean;
}

export function useNoteFilters() {
  const [filters, setFilters] = useState<FilterState>({
    searchTerm: '',
    selectedTags: [],
    dateRange: { start: null, end: null },
    sortBy: 'updatedAt',
    sortOrder: 'desc',
    includeArchived: false
  });

  // Debounced search
  const debouncedSearchTerm = useDebounce(filters.searchTerm, 300);

  const updateFilter = useCallback(<K extends keyof FilterState>(
    key: K,
    value: FilterState[K]
  ) => {
    setFilters(prev => ({ ...prev, [key]: value }));
  }, []);

  const resetFilters = useCallback(() => {
    setFilters({
      searchTerm: '',
      selectedTags: [],
      dateRange: { start: null, end: null },
      sortBy: 'updatedAt',
      sortOrder: 'desc',
      includeArchived: false
    });
  }, []);

  const applyFilters = useCallback((notes: Note[]): Note[] => {
    let filtered = notes;

    // Search filtering
    if (debouncedSearchTerm) {
      filtered = NoteSearcher.search(filtered, {
        searchTerm: debouncedSearchTerm,
        fields: ['title', 'content', 'tags']
      });
    }

    // Tag filtering
    if (filters.selectedTags.length > 0) {
      filtered = filtered.filter(note =>
        filters.selectedTags.every(tag => note.tags.includes(tag))
      );
    }

    // Date range filtering
    if (filters.dateRange.start || filters.dateRange.end) {
      filtered = filtered.filter(note => {
        const noteDate = new Date(note.createdAt);
        if (filters.dateRange.start && noteDate < filters.dateRange.start) return false;
        if (filters.dateRange.end && noteDate > filters.dateRange.end) return false;
        return true;
      });
    }

    // Archive filtering
    if (!filters.includeArchived) {
      filtered = filtered.filter(note => !note.isArchived);
    }

    // Sorting
    filtered.sort((a, b) => {
      const aValue = a[filters.sortBy];
      const bValue = b[filters.sortBy];
      
      let comparison = 0;
      if (aValue < bValue) comparison = -1;
      if (aValue > bValue) comparison = 1;
      
      return filters.sortOrder === 'desc' ? -comparison : comparison;
    });

    return filtered;
  }, [filters, debouncedSearchTerm]);

  return {
    filters,
    updateFilter,
    resetFilters,
    applyFilters
  };
}
```

### Tag Management System

```typescript
// hooks/useTagManager.ts
interface TagStats {
  name: string;
  count: number;
  color?: string;
}

export function useTagManager() {
  const { notes } = useAppStore();

  const allTags = useMemo(() => {
    const tagCounts = new Map<string, number>();
    
    notes.forEach(note => {
      note.tags.forEach(tag => {
        tagCounts.set(tag, (tagCounts.get(tag) || 0) + 1);
      });
    });

    return Array.from(tagCounts.entries())
      .map(([name, count]) => ({ name, count }))
      .sort((a, b) => b.count - a.count);
  }, [notes]);

  const getTagSuggestions = useCallback((input: string): string[] => {
    if (!input.trim()) return [];
    
    const inputLower = input.toLowerCase();
    return allTags
      .map(tag => tag.name)
      .filter(tag => tag.toLowerCase().includes(inputLower))
      .slice(0, 5);
  }, [allTags]);

  const createTag = useCallback((tagName: string): string => {
    return tagName.trim().toLowerCase().replace(/\s+/g, '-');
  }, []);

  return {
    allTags,
    getTagSuggestions,
    createTag
  };
}
```

**Learning Focus:** This demonstrates how to create complex computed values with useMemo and how to build suggestion systems.

---

## Phase 7: Theming System & Responsive Design

### CSS Custom Properties with TypeScript

```typescript
// lib/types/theme.ts
export interface Theme {
  name: string;
  colors: {
    primary: string;
    primaryForeground: string;
    secondary: string;
    secondaryForeground: string;
    background: string;
    foreground: string;
    muted: string;
    mutedForeground: string;
    border: string;
    input: string;
    ring: string;
  };
  fonts: {
    sans: string;
    serif: string;
    mono: string;
  };
  spacing: {
    scale: number;
  };
}

export const themes: Record<string, Theme> = {
  light: {
    name: 'Light',
    colors: {
      primary: '222.2 84% 4.9%',
      primaryForeground: '210 40% 98%',
      secondary: '210 40% 96%',
      secondaryForeground: '222.2 84% 4.9%',
      background: '0 0% 100%',
      foreground: '222.2 84% 4.9%',
      muted: '210 40% 96%',
      mutedForeground: '215.4 16.3% 46.9%',
      border: '214.3 31.8% 91.4%',
      input: '214.3 31.8% 91.4%',
      ring: '222.2 84% 4.9%',
    },
    fonts: {
      sans: 'Inter, system-ui, sans-serif',
      serif: 'Georgia, serif',
      mono: 'JetBrains Mono, monospace'
    },
    spacing: {
      scale: 1
    }
  },
  dark: {
    name: 'Dark',
    colors: {
      primary: '210 40% 98%',
      primaryForeground: '222.2 84% 4.9%',
      secondary: '222.2 84% 4.9%',
      secondaryForeground: '210 40% 98%',
      background: '222.2 84% 4.9%',
      foreground: '210 40% 98%',
      muted: '217.2 32.6% 17.5%',
      mutedForeground: '215 20.2% 65.1%',
      border: '217.2 32.6% 17.5%',
      input: '217.2 32.6% 17.5%',
      ring: '212.7 26.8% 83.9%',
    },
    fonts: {
      sans: 'Inter, system-ui, sans-serif',
      serif: 'Georgia, serif',
      mono: 'JetBrains Mono, monospace'
    },
    spacing: {
      scale: 1
    }
  }
};
```

### Theme Provider Implementation

```typescript
// contexts/ThemeContext.tsx
interface ThemeContextValue {
  currentTheme: Theme;
  themeName: string;
  setTheme: (themeName: string) => void;
  customColors: Partial<Theme['colors']>;
  updateCustomColors: (colors: Partial<Theme['colors']>) => void;
}

const ThemeContext = createContext<ThemeContextValue | undefined>(undefined);

interface ThemeProviderProps {
  children: React.ReactNode;
}

export function ThemeProvider({ children }: ThemeProviderProps) {
  const [themeName, setThemeName] = useState(() => {
    if (typeof window !== 'undefined') {
      return localStorage.getItem('theme') || 'light';
    }
    return 'light';
  });

  const [customColors, setCustomColors] = useState<Partial<Theme['colors']>>(() => {
    if (typeof window !== 'undefined') {
      const stored = localStorage.getItem('customColors');
      return stored ? JSON.parse(stored) : {};
    }
    return {};
  });

  const currentTheme = useMemo(() => {
    const baseTheme = themes[themeName] || themes.light;
    return {
      ...baseTheme,
      colors: { ...baseTheme.colors, ...customColors }
    };
  }, [themeName, customColors]);

  useEffect(() => {
    const root = document.documentElement;
    
    Object.entries(currentTheme.colors).forEach(([key, value]) => {
      root.style.setProperty(`--${key}`, value);
    });

    Object.entries(currentTheme.fonts).forEach(([key, value]) => {
      root.style.setProperty(`--font-${key}`, value);
    });

    root.style.setProperty('--spacing-scale', currentTheme.spacing.scale.toString());
    
    localStorage.setItem('theme', themeName);
    localStorage.setItem('customColors', JSON.stringify(customColors));
  }, [currentTheme, themeName, customColors]);

  const setTheme = useCallback((newThemeName: string) => {
    setThemeName(newThemeName);
  }, []);

  const updateCustomColors = useCallback((colors: Partial<Theme['colors']>) => {
    setCustomColors(prev => ({ ...prev, ...colors }));
  }, []);

  return (
    <ThemeContext.Provider value={{
      currentTheme,
      themeName,
      setTheme,
      customColors,
      updateCustomColors
    }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
}
```

### Responsive Design with Tailwind

```typescript
// tailwind.config.js with TypeScript
import type { Config } from 'tailwindcss';

const config: Config = {
  darkMode: 'class',
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          DEFAULT: 'hsl(var(--primary))',
          foreground: 'hsl(var(--primary-foreground))',
        },
        secondary: {
          DEFAULT: 'hsl(var(--secondary))',
          foreground: 'hsl(var(--secondary-foreground))',
        },
        background: 'hsl(var(--background))',
        foreground: 'hsl(var(--foreground))',
        muted: {
          DEFAULT: 'hsl(var(--muted))',
          foreground: 'hsl(var(--muted-foreground))',
        },
        border: 'hsl(var(--border))',
        input: 'hsl(var(--input))',
        ring: 'hsl(var(--ring))',
      },
      fontFamily: {
        sans: ['var(--font-sans)'],
        serif: ['var(--font-serif)'],
        mono: ['var(--font-mono)'],
      },
      spacing: {
        'scale': 'calc(1rem * var(--spacing-scale))',
      },
      animation: {
        'slide-in-right': 'slide-in-right 0.3s ease-out',
        'slide-out-right': 'slide-out-right 0.3s ease-in',
        'fade-in': 'fade-in 0.2s ease-out',
      },
      keyframes: {
        'slide-in-right': {
          '0%': { transform: 'translateX(100%)' },
          '100%': { transform: 'translateX(0)' },
        },
        'slide-out-right': {
          '0%': { transform: 'translateX(0)' },
          '100%': { transform: 'translateX(100%)' },
        },
        'fade-in': {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
      },
    },
  },
  plugins: [],
};

export default config;
```

**Learning Focus:** This approach creates a flexible theming system that supports both predefined themes and custom user preferences while maintaining type safety.

---

## Phase 8: Accessibility & Keyboard Navigation

### ARIA Implementation Strategy

```typescript
// hooks/useAriaAnnouncements.ts
export function useAriaAnnouncements() {
  const announce = useCallback((message: string, priority: 'polite' | 'assertive' = 'polite') => {
    const announcement = document.createElement('div');
    announcement.setAttribute('aria-live', priority);
    announcement.setAttribute('aria-atomic', 'true');
    announcement.className = 'sr-only';
    announcement.textContent = message;
    
    document.body.appendChild(announcement);
    
    setTimeout(() => {
      document.body.removeChild(announcement);
    }, 1000);
  }, []);

  return { announce };
}
```

### Keyboard Navigation Hook

```typescript
// hooks/useKeyboardNavigation.ts
interface KeyboardNavigationOptions {
  items: string[]; // Array of item IDs
  selectedId: string | null;
  onSelect: (id: string) => void;
  onEscape?: () => void;
  loop?: boolean;
}

export function useKeyboardNavigation({
  items,
  selectedId,
  onSelect,
  onEscape,
  loop = true
}: KeyboardNavigationOptions) {
  const selectedIndex = selectedId ? items.indexOf(selectedId) : -1;

  const handleKeyDown = useCallback((event: React.KeyboardEvent) => {
    switch (event.key) {
      case 'ArrowDown':
        event.preventDefault();
        const nextIndex = selectedIndex < items.length - 1 
          ? selectedIndex + 1 
          : loop ? 0 : selectedIndex;
        if (items[nextIndex]) onSelect(items[nextIndex]);
        break;

      case 'ArrowUp':
        event.preventDefault();
        const prevIndex = selectedIndex > 0 
          ? selectedIndex - 1 
          : loop ? items.length - 1 : selectedIndex;
        if (items[prevIndex]) onSelect(items[prevIndex]);
        break;

      case 'Home':
        event.preventDefault();
        if (items[0]) onSelect(items[0]);
        break;

      case 'End':
        event.preventDefault();
        const lastItem = items[items.length - 1];
        if (lastItem) onSelect(lastItem);
        break;

      case 'Escape':
        event.preventDefault();
        onEscape?.();
        break;

      case 'Enter':
      case ' ':
        event.preventDefault();
        if (selectedId) onSelect(selectedId);
        break;
    }
  }, [selectedIndex, items, selectedId, onSelect, onEscape, loop]);

  return { handleKeyDown };
}
```

### Accessible Component Patterns

```typescript
// components/ui/ComboBox.tsx
interface ComboBoxProps {
  options: Array<{ id: string; label: string; }>;
  value: string | null;
  onChange: (value: string | null) => void;
  placeholder?: string;
  label: string;
}

export function ComboBox({ options, value, onChange, placeholder, label }: ComboBoxProps) {
  const [isOpen, setIsOpen] = useState(false);
  const [searchTerm, setSearchTerm] = useState('');
  const inputRef = useRef<HTMLInputElement>(null);
  const listboxRef = useRef<HTMLUListElement>(null);
  const { announce } = useAriaAnnouncements();

  const filteredOptions = useMemo(() => {
    return options.filter(option => 
      option.label.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [options, searchTerm]);

  const { handleKeyDown } = useKeyboardNavigation({
    items: filteredOptions.map(option => option.id),
    selectedId: value,
    onSelect: (id) => {
      onChange(id);
      setIsOpen(false);
      announce(`${options.find(opt => opt.id === id)?.label} selected`);
    },
    onEscape: () => {
      setIsOpen(false);
      inputRef.current?.focus();
    }
  });

  const selectedOption = options.find(option => option.id === value);

  return (
    <div className="relative">
      <label htmlFor="combobox-input" className="block text-sm font-medium mb-1">
        {label}
      </label>
      
      <div className="relative">
        <input
          ref={inputRef}
          id="combobox-input"
          type="text"
          value={searchTerm || selectedOption?.label || ''}
          onChange={(e) => setSearchTerm(e.target.value)}
          onFocus={() => setIsOpen(true)}
          onBlur={() => setTimeout(() => setIsOpen(false), 200)}
          placeholder={placeholder}
          role="combobox"
          aria-expanded={isOpen}
          aria-haspopup="listbox"
          aria-owns="combobox-listbox"
          aria-describedby={`${label.toLowerCase().replace(/\s+/g, '-')}-desc`}
          className="w-full p-2 border rounded-md focus:ring-2 focus:ring-primary"
        />
        
        <button
          type="button"
          onClick={() => setIsOpen(!isOpen)}
          aria-label="Toggle options"
          className="absolute right-2 top-1/2 transform -translate-y-1/2"
        >
          ▼
        </button>
      </div>

      {isOpen && (
        <ul
          ref={listboxRef}
          id="combobox-listbox"
          role="listbox"
          onKeyDown={handleKeyDown}
          className="absolute z-10 w-full mt-1 bg-white border rounded-md shadow-lg max-h-60 overflow-auto"
        >
          {filteredOptions.map((option) => (
            <li
              key={option.id}
              role="option"
              aria-selected={option.id === value}
              onClick={() => onChange(option.id)}
              className={cn(
                "px-4 py-2 cursor-pointer hover:bg-gray-100",
                option.id === value && "bg-primary text-primary-foreground"
              )}
            >
              {option.label}
            </li>
          ))}
          
          {filteredOptions.length === 0 && (
            <li role="option" className="px-4 py-2 text-gray-500">
              No options found
            </li>
          )}
        </ul>
      )}
      
      <div
        id={`${label.toLowerCase().replace(/\s+/g, '-')}-desc`}
        className="sr-only"
      >
        Type to search options. Use arrow keys to navigate, Enter to select, Escape to close.
      </div>
    </div>
  );
}
```

**Learning Focus:** This demonstrates comprehensive accessibility implementation including ARIA attributes, keyboard navigation, and screen reader support.

---

## Phase 9: Performance Optimization & Testing

### React Performance Patterns

```typescript
// hooks/useVirtualization.ts
interface VirtualizationOptions {
  items: unknown[];
  itemHeight: number;
  containerHeight: number;
  overscan?: number;
}

export function useVirtualization({
  items,
  itemHeight,
  containerHeight,
  overscan = 5
}: VirtualizationOptions) {
  const [scrollTop, setScrollTop] = useState(0);

  const visibleRange = useMemo(() => {
    const start = Math.max(0, Math.floor(scrollTop / itemHeight) - overscan);
    const visibleCount = Math.ceil(containerHeight / itemHeight);
    const end = Math.min(items.length - 1, start + visibleCount + overscan * 2);

    return { start, end };
  }, [scrollTop, itemHeight, containerHeight, overscan, items.length]);

  const virtualItems = useMemo(() => {
    const result = [];
    for (let i = visibleRange.start; i <= visibleRange.end; i++) {
      result.push({
        index: i,
        item: items[i],
        top: i * itemHeight
      });
    }
    return result;
  }, [items, visibleRange, itemHeight]);

  const totalHeight = items.length * itemHeight;

  const handleScroll = useCallback((e: React.UIEvent<HTMLDivElement>) => {
    setScrollTop(e.currentTarget.scrollTop);
  }, []);

  return {
    virtualItems,
    totalHeight,
    handleScroll
  };
}
```

### Memoization Strategies

```typescript
// components/features/NotesList.tsx
interface NotesListProps {
  notes: Note[];
  selectedNoteId: string | null;
  onSelectNote: (note: Note) => void;
  searchTerm: string;
}

const NoteCard = React.memo<{
  note: Note;
  isSelected: boolean;
  onSelect: (note: Note) => void;
  searchTerm: string;
}>(({ note, isSelected, onSelect, searchTerm }) => {
  const handleClick = useCallback(() => {
    onSelect(note);
  }, [note, onSelect]);

  const highlightedTitle = useMemo(() => {
    return NoteSearcher.highlightMatches(note.title, searchTerm);
  }, [note.title, searchTerm]);

  const previewText = useMemo(() => {
    const text = note.content.substring(0, 150) + '...';
    return NoteSearcher.highlightMatches(text, searchTerm);
  }, [note.content, searchTerm]);

  return (
    <article
      onClick={handleClick}
      className={cn(
        "p-4 border-b cursor-pointer transition-colors",
        isSelected && "bg-primary/10 border-primary"
      )}
      aria-selected={isSelected}
      role="option"
    >
      <h3 
        className="font-semibold mb-2"
        dangerouslySetInnerHTML={{ __html: highlightedTitle }}
      />
      <p 
        className="text-sm text-muted-foreground mb-2"
        dangerouslySetInnerHTML={{ __html: previewText }}
      />
      <div className="flex justify-between items-center text-xs text-muted-foreground">
        <time dateTime={note.updatedAt.toISOString()}>
          {format(note.updatedAt, 'MMM d, yyyy')}
        </time>
        <span>{note.metadata.wordCount} words</span>
      </div>
    </article>
  );
});

export const NotesList = React.memo<NotesListProps>(({ 
  notes, 
  selectedNoteId, 
  onSelectNote, 
  searchTerm 
}) => {
  const { virtualItems, totalHeight, handleScroll } = useVirtualization({
    items: notes,
    itemHeight: 120,
    containerHeight: 600
  });

  return (
    <div
      className="h-[600px] overflow-auto"
      onScroll={handleScroll}
      role="listbox"
      aria-label="Notes list"
    >
      <div style={{ height: totalHeight, position: 'relative' }}>
        {virtualItems.map(({ index, item: note, top }) => (
          <div
            key={note.id}
            style={{
              position: 'absolute',
              top,
              left: 0,
              right: 0,
              height: 120
            }}
          >
            <NoteCard
              note={note}
              isSelected={note.id === selectedNoteId}
              onSelect={onSelectNote}
              searchTerm={searchTerm}
            />
          </div>
        ))}
      </div>
    </div>
  );
});
```

### Testing Strategy

```typescript
// __tests__/components/NoteForm.test.tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { NoteForm } from '@/components/forms/NoteForm';
import type { Note } from '@/lib/types/note';

const mockNote: Note = {
  id: '1',
  title: 'Test Note',
  content: 'This is test content',
  tags: ['test', 'sample'],
  createdAt: new Date('2024-01-01'),
  updatedAt: new Date('2024-01-01'),
  isArchived: false,
  metadata: { wordCount: 4, readingTime: 1 }
};

describe('NoteForm', () => {
  const mockOnSubmit = jest.fn();
  const mockOnCancel = jest.fn();

  beforeEach(() => {
    mockOnSubmit.mockClear();
    mockOnCancel.mockClear();
  });

  it('renders create form correctly', () => {
    render(
      <NoteForm onSubmit={mockOnSubmit} onCancel={mockOnCancel} />
    );

    expect(screen.getByLabelText(/title/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/content/i)).toBeInTheDocument();
    expect(screen.getByRole('button', { name: /create note/i })).toBeInTheDocument();
  });

  it('renders edit form with existing note data', () => {
    render(
      <NoteForm 
        note={mockNote} 
        onSubmit={mockOnSubmit} 
        onCancel={mockOnCancel} 
      />
    );

    expect(screen.getByDisplayValue('Test Note')).toBeInTheDocument();
    expect(screen.getByDisplayValue('This is test content')).toBeInTheDocument();
    expect(screen.getByRole('button', { name: /update note/i })).toBeInTheDocument();
  });

  it('validates required fields', async () => {
    const user = userEvent.setup();
    
    render(
      <NoteForm onSubmit={mockOnSubmit} onCancel={mockOnCancel} />
    );

    await user.click(screen.getByRole('button', { name: /create note/i }));

    await waitFor(() => {
      expect(screen.getByText(/title is required/i)).toBeInTheDocument();
      expect(screen.getByText(/content is required/i)).toBeInTheDocument();
    });

    expect(mockOnSubmit).not.toHaveBeenCalled();
  });

  it('submits form with valid data', async () => {
    const user = userEvent.setup();
    
    render(
      <NoteForm onSubmit={mockOnSubmit} onCancel={mockOnCancel} />
    );

    await user.type(screen.getByLabelText(/title/i), 'New Note');
    await user.type(screen.getByLabelText(/content/i), 'New note content');
    
    await user.click(screen.getByRole('button', { name: /create note/i }));

    await waitFor(() => {
      expect(mockOnSubmit).toHaveBeenCalledWith({
        title: 'New Note',
        content: 'New note content',
        tags: []
      });
    });
  });

  it('shows word count dynamically', async () => {
    const user = userEvent.setup();
    
    render(
      <NoteForm onSubmit={mockOnSubmit} onCancel={mockOnCancel} />
    );

    const contentField = screen.getByLabelText(/content/i);
    await user.type(contentField, 'This has four words');

    expect(screen.getByText('4 words')).toBeInTheDocument();
  });
});
```

**Learning Focus:** This testing approach covers component behavior, user interactions, and validation while demonstrating TypeScript testing patterns.

---

## Phase 10: Full-Stack Migration Strategy

### API Route Architecture

```typescript
// app/api/notes/route.ts (Next.js 14 App Router)
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod';
import { notesService } from '@/lib/services/notesService';
import { authenticateUser } from '@/lib/auth/middleware';

const createNoteSchema = z.object({
  title: z.string().min(1).max(100),
  content: z.string().min(1),
  tags: z.array(z.string()).max(10).default([])
});

export async function GET(request: NextRequest) {
  try {
    const user = await authenticateUser(request);
    const { searchParams } = new URL(request.url);
    
    const options = {
      searchTerm: searchParams.get('search') || undefined,
      tags: searchParams.getAll('tags'),
      includeArchived: searchParams.get('includeArchived') === 'true',
      page: parseInt(searchParams.get('page') || '1'),
      limit: parseInt(searchParams.get('limit') || '20')
    };

    const result = await notesService.findAll(user.id, options);
    
    return NextResponse.json(result);
  } catch (error) {
    if (error instanceof Error) {
      return NextResponse.json(
        { error: error.message },
        { status: error.name === 'UnauthorizedError' ? 401 : 500 }
      );
    }
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    );
  }
}

export async function POST(request: NextRequest) {
  try {
    const user = await authenticateUser(request);
    const body = await request.json();
    
    const validatedData = createNoteSchema.parse(body);
    const note = await notesService.create(user.id, validatedData);
    
    return NextResponse.json(note, { status: 201 });
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json(
        { error: 'Validation error', details: error.errors },
        { status: 400 }
      );
    }
    
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    );
  }
}
```

### Database Integration with Prisma

```typescript
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql" // or "sqlite" for development
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  notes     Note[]
  
  @@map("users")
}

model Note {
  id          String   @id @default(cuid())
  title       String
  content     String
  tags        String[]
  isArchived  Boolean  @default(false)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  authorId    String
  author      User     @relation(fields: [authorId], references: [id], onDelete: Cascade)
  
  @@map("notes")
  @@index([authorId])
  @@index([createdAt])
  @@index([updatedAt])
}
```

### Data Access Layer

```typescript
// lib/services/notesService.ts
import { PrismaClient } from '@prisma/client';
import type { Note, CreateNoteInput, UpdateNoteInput } from '@/lib/types/note';

const prisma = new PrismaClient();

export class NotesService {
  async findAll(userId: string, options: FindNotesOptions = {}) {
    const {
      searchTerm,
      tags,
      includeArchived = false,
      page = 1,
      limit = 20
    } = options;

    const where: any = {
      authorId: userId,
      ...(includeArchived ? {} : { isArchived: false })
    };

    if (searchTerm) {
      where.OR = [
        { title: { contains: searchTerm, mode: 'insensitive' } },
        { content: { contains: searchTerm, mode: 'insensitive' } },
        { tags: { has: searchTerm } }
      ];
    }

    if (tags?.length) {
      where.tags = { hasEvery: tags };
    }

    const [notes, total] = await Promise.all([
      prisma.note.findMany({
        where,
        orderBy: { updatedAt: 'desc' },
        skip: (page - 1) * limit,
        take: limit
      }),
      prisma.note.count({ where })
    ]);

    return {
      notes: notes.map(this.transformPrismaNote),
      pagination: {
        page,
        limit,
        total,
        totalPages: Math.ceil(total / limit)
      }
    };
  }

  async create(userId: string, input: CreateNoteInput): Promise<Note> {
    const note = await prisma.note.create({
      data: {
        ...input,
        authorId: userId
      }
    });

    return this.transformPrismaNote(note);
  }

  private transformPrismaNote(prismaNote: any): Note {
    return {
      ...prismaNote,
      metadata: {
        wordCount: prismaNote.content.split(/\s+/).length,
        readingTime: Math.ceil(prismaNote.content.split(/\s+/).length / 200)
      }
    };
  }
}

export const notesService = new NotesService();
```

### Client-Side API Integration

```typescript
// lib/api/notesApi.ts
interface ApiResponse<T> {
  data?: T;
  error?: string;
  details?: unknown;
}

class NotesApi {
  private baseUrl = '/api/notes';

  async findAll(options: FindNotesOptions = {}): Promise<ApiResponse<{
    notes: Note[];
    pagination: PaginationInfo;
  }>> {
    try {
      const params = new URLSearchParams();
      
      if (options.searchTerm) params.set('search', options.searchTerm);
      if (options.tags?.length) options.tags.forEach(tag => params.append('tags', tag));
      if (options.includeArchived) params.set('includeArchived', 'true');
      if (options.page) params.set('page', options.page.toString());
      if (options.limit) params.set('limit', options.limit.toString());

      const response = await fetch(`${this.baseUrl}?${params}`);
      
      if (!response.ok) {
        const errorData = await response.json();
        return { error: errorData.error };
      }

      const data = await response.json();
      return { data };
    } catch (error) {
      return { error: 'Network error' };
    }
  }

  async create(input: CreateNoteInput): Promise<ApiResponse<Note>> {
    try {
      const response = await fetch(this.baseUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(input)
      });

      if (!response.ok) {
        const errorData = await response.json();
        return { error: errorData.error, details: errorData.details };
      }

      const data = await response.json();
      return { data };
    } catch (error) {
      return { error: 'Network error' };
    }
  }
}

export const notesApi = new NotesApi();
```

**Learning Focus:** This migration strategy allows you to gradually replace local storage with API calls while maintaining the same component interfaces.

---

## Phase 11: Authentication Architecture

### NextAuth.js Integration

```typescript
// app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth';
import { PrismaAdapter } from '@auth/prisma-adapter';
import GoogleProvider from 'next-auth/providers/google';
import CredentialsProvider from 'next-auth/providers/credentials';
import { prisma } from '@/lib/prisma';
import { verifyPassword } from '@/lib/auth/password';

const handler = NextAuth({
  adapter: PrismaAdapter(prisma),
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
    
    CredentialsProvider({
      name: 'credentials',
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' }
      },
      async authorize(credentials) {
        if (!credentials?.email || !credentials?.password) return null;

        const user = await prisma.user.findUnique({
          where: { email: credentials.email }
        });

        if (!user || !user.hashedPassword) return null;

        const isPasswordValid = await verifyPassword(
          credentials.password,
          user.hashedPassword
        );

        if (!isPasswordValid) return null;

        return {
          id: user.id,
          email: user.email,
          name: user.name,
        };
      }
    })
  ],
  
  session: {
    strategy: 'jwt'
  },
  
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.sub = user.id;
      }
      return token;
    },
    
    async session({ session, token }) {
      if (session.user && token.sub) {
        session.user.id = token.sub;
      }
      return session;
    }
  },
  
  pages: {
    signIn: '/auth/signin',
    signUp: '/auth/signup',
    error: '/auth/error'
  }
});

export { handler as GET, handler as POST };
```

### Authentication Middleware

```typescript
// middleware.ts
import { withAuth } from 'next-auth/middleware';
import { NextResponse } from 'next/server';

export default withAuth(
  function middleware(req) {
    // Add custom logic here if needed
    return NextResponse.next();
  },
  {
    callbacks: {
      authorized: ({ token, req }) => {
        // Protect API routes
        if (req.nextUrl.pathname.startsWith('/api/notes')) {
          return !!token;
        }
        
        // Protect app routes
        if (req.nextUrl.pathname.startsWith('/notes')) {
          return !!token;
        }
        
        return true;
      }
    }
  }
);

export const config = {
  matcher: ['/api/notes/:path*', '/notes/:path*']
};
```

### Client-Side Auth Integration

```typescript
// components/providers/AuthProvider.tsx
'use client';

import { SessionProvider } from 'next-auth/react';
import { useSession } from 'next-auth/react';
import { useRouter } from 'next/navigation';
import { useEffect } from 'react';

interface AuthProviderProps {
  children: React.ReactNode;
}

export function AuthProvider({ children }: AuthProviderProps) {
  return (
    <SessionProvider>
      <AuthGuard>
        {children}
      </AuthGuard>
    </SessionProvider>
  );
}

function AuthGuard({ children }: { children: React.ReactNode }) {
  const { data: session, status } = useSession();
  const router = useRouter();

  useEffect(() => {
    if (status === 'loading') return; // Still loading

    if (!session) {
      router.push('/auth/signin');
      return;
    }
  }, [session, status, router]);

  if (status === 'loading') {
    return <div>Loading...</div>;
  }

  if (!session) {
    return null;
  }

  return <>{children}</>;
}
```

**Learning Focus:** This authentication setup provides multiple login options while maintaining type safety and protecting both API routes and pages.

---

## Phase 12: Deployment & Production Considerations

### Environment Configuration

```typescript
// lib/config/environment.ts
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  DATABASE_URL: z.string().url(),
  NEXTAUTH_SECRET: z.string().min(32),
  NEXTAUTH_URL: z.string().url(),
  GOOGLE_CLIENT_ID: z.string().optional(),
  GOOGLE_CLIENT_SECRET: z.string().optional(),
  REDIS_URL: z.string().url().optional(),
});

export const env = envSchema.parse(process.env);

export const isDevelopment = env.NODE_ENV === 'development';
export const isProduction = env.NODE_ENV === 'production';
export const isTesting = env.NODE_ENV === 'test';
```

### Performance Monitoring

```typescript
// lib/monitoring/performance.ts
export class PerformanceMonitor {
  static measureAsync<T>(
    name: string,
    fn: () => Promise<T>
  ): Promise<T> {
    return new Promise(async (resolve, reject) => {
      const start = performance.now();
      
      try {
        const result = await fn();
        const duration = performance.now() - start;
        
        if (typeof window !== 'undefined') {
          console.log(`${name} took ${duration}ms`);
        }
        
        resolve(result);
      } catch (error) {
        const duration = performance.now() - start;
        console.error(`${name} failed after ${duration}ms:`, error);
        reject(error);
      }
    });
  }

  static measureComponent<P extends {}>(
    Component: React.ComponentType<P>,
    displayName?: string
  ): React.ComponentType<P> {
    const MeasuredComponent = (props: P) => {
      const renderStart = performance.now();
      
      useEffect(() => {
        const renderTime = performance.now() - renderStart;
        console.log(`${displayName || Component.name} render: ${renderTime}ms`);
      });

      return <Component {...props} />;
    };

    MeasuredComponent.displayName = `Measured(${displayName || Component.name})`;
    return MeasuredComponent;
  }
}
```

### Build Optimization

```typescript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    typedRoutes: true,
  },
  
  compiler: {
    removeConsole: process.env.NODE_ENV === 'production',
  },
  
  webpack: (config, { dev, isServer }) => {
    if (!dev && !isServer) {
      // Bundle analyzer in development
      if (process.env.ANALYZE === 'true') {
        const { BundleAnalyzerPlugin } = require('webpack-bundle-analyzer');
        config.plugins.push(
          new BundleAnalyzerPlugin({
            analyzerMode: 'static',
            openAnalyzer: false,
          })
        );
      }
    }
    
    return config;
  },
  
  images: {
    domains: ['images.unsplash.com'], // Add allowed image domains
  },
  
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'X-Frame-Options',
            value: 'DENY',
          },
          {
            key: 'X-XSS-Protection',
            value: '1; mode=block',
          },
        ],
      },
    ];
  },
};

module.exports = nextConfig;
```

## Implementation Workflow

### Recommended Development Sequence

1. **Week 1-2**: Set up project foundation, TypeScript configuration, and basic routing
2. **Week 3-4**: Implement core component architecture and design system
3. **Week 5-6**: Build state management and local storage integration
4. **Week 7-8**: Implement CRUD operations and advanced features
5. **Week 9-10**: Add theming, responsive design, and accessibility
6. **Week 11-12**: Performance optimization and testing
7. **Week 13-14**: Backend migration and authentication
8. **Week 15-16**: Production deployment and monitoring

### Key Learning Milestones

- **TypeScript Mastery**: Advanced type patterns, generic constraints, and utility types
- **React Patterns**: Custom hooks, compound components, and performance optimization
- **Next.js Architecture**: App Router, API routes, and middleware
- **State Management**: Zustand patterns and data synchronization
- **Testing Strategy**: Component testing, integration testing, and E2E testing
- **Performance**: Bundle optimization, code splitting, and monitoring
- **Production**: Deployment strategies, monitoring, and maintenance

This architectural blueprint provides a comprehensive learning path that balances theoretical understanding with practical implementation, allowing you to build expertise in modern web development while creating a production-ready application.