# Project Structure Template - Prime Notes

This template provides a complete file and folder structure for the note-taking application, including example files, naming conventions, and organizational principles.

## Complete Project Structure

```
prime-notes/
├── .env                           # Environment variables (local)
├── .env.example                   # Environment variables template
├── .gitignore                     # Git ignore rules
├── .eslintrc.json                 # ESLint configuration
├── .prettierrc                    # Prettier configuration
├── next.config.js                 # Next.js configuration
├── package.json                   # Dependencies and scripts
├── tailwind.config.ts             # Tailwind CSS configuration
├── tsconfig.json                  # TypeScript configuration
├── README.md                      # Project documentation
├── middleware.ts                  # Next.js middleware for auth/routing
├── 
├── app/                          # Next.js 14 App Router
│   ├── globals.css               # Global styles and Tailwind imports
│   ├── layout.tsx                # Root layout component
│   ├── page.tsx                  # Home/landing page
│   ├── loading.tsx               # Global loading UI
│   ├── error.tsx                 # Global error boundary
│   ├── not-found.tsx             # 404 page
│   │
│   ├── (auth)/                   # Route group for authentication
│   │   ├── layout.tsx            # Auth layout (minimal)
│   │   ├── signin/
│   │   │   └── page.tsx          # Sign in page
│   │   ├── signup/
│   │   │   └── page.tsx          # Sign up page
│   │   └── forgot-password/
│   │       └── page.tsx          # Password reset page
│   │
│   ├── (dashboard)/              # Route group for main app
│   │   ├── layout.tsx            # Dashboard layout with sidebar
│   │   ├── notes/
│   │   │   ├── page.tsx          # Notes listing page
│   │   │   ├── loading.tsx       # Notes loading state
│   │   │   ├── [id]/
│   │   │   │   ├── page.tsx      # Individual note page
│   │   │   │   ├── edit/
│   │   │   │   │   └── page.tsx  # Edit note page
│   │   │   │   └── loading.tsx   # Note loading state
│   │   │   └── new/
│   │   │       └── page.tsx      # Create new note page
│   │   │
│   │   ├── archive/
│   │   │   └── page.tsx          # Archived notes page
│   │   │
│   │   ├── search/
│   │   │   └── page.tsx          # Advanced search page
│   │   │
│   │   └── settings/
│   │       ├── page.tsx          # Settings overview
│   │       ├── profile/
│   │       │   └── page.tsx      # Profile settings
│   │       ├── preferences/
│   │       │   └── page.tsx      # Theme and UI preferences
│   │       └── data/
│   │           └── page.tsx      # Data export/import
│   │
│   └── api/                      # API routes
│       ├── auth/
│       │   └── [...nextauth]/
│       │       └── route.ts      # NextAuth.js configuration
│       ├── notes/
│       │   ├── route.ts          # GET /api/notes, POST /api/notes
│       │   ├── [id]/
│       │   │   └── route.ts      # GET/PUT/DELETE /api/notes/[id]
│       │   ├── search/
│       │   │   └── route.ts      # POST /api/notes/search
│       │   └── export/
│       │       └── route.ts      # GET /api/notes/export
│       ├── tags/
│       │   └── route.ts          # GET /api/tags
│       └── user/
│           ├── profile/
│           │   └── route.ts      # GET/PUT /api/user/profile
│           └── preferences/
│               └── route.ts      # GET/PUT /api/user/preferences
│
├── components/                   # React components
│   ├── ui/                      # Base UI components (atoms)
│   │   ├── Button.tsx           # Polymorphic button component
│   │   ├── Input.tsx            # Input with validation states
│   │   ├── TextArea.tsx         # Textarea component
│   │   ├── Label.tsx            # Form label component
│   │   ├── Badge.tsx            # Badge/chip component
│   │   ├── Card.tsx             # Card container component
│   │   ├── Modal.tsx            # Modal/dialog component
│   │   ├── Dropdown.tsx         # Dropdown menu component
│   │   ├── Toast.tsx            # Toast notification
│   │   ├── Loading.tsx          # Loading spinner/skeleton
│   │   ├── Tooltip.tsx          # Tooltip component
│   │   ├── Separator.tsx        # Visual separator
│   │   ├── ScrollArea.tsx       # Custom scrollable area
│   │   └── index.ts             # Re-export all UI components
│   │
│   ├── forms/                   # Form-specific components
│   │   ├── NoteForm.tsx         # Main note creation/editing form
│   │   ├── SearchForm.tsx       # Advanced search form
│   │   ├── TagsInput.tsx        # Tag selection component
│   │   ├── RichTextEditor.tsx   # Rich text editing component
│   │   ├── FileUpload.tsx       # File upload component
│   │   └── FormField.tsx        # Reusable form field wrapper
│   │
│   ├── layout/                  # Layout components
│   │   ├── AppLayout.tsx        # Main application layout
│   │   ├── Sidebar.tsx          # Navigation sidebar
│   │   ├── Header.tsx           # Top header/navigation
│   │   ├── Footer.tsx           # Footer component
│   │   ├── Navigation.tsx       # Navigation menu component
│   │   ├── Breadcrumb.tsx       # Breadcrumb navigation
│   │   └── MobileMenu.tsx       # Mobile navigation menu
│   │
│   ├── features/                # Feature-specific components
│   │   ├── notes/
│   │   │   ├── NotesList.tsx    # Notes listing component
│   │   │   ├── NoteCard.tsx     # Individual note card
│   │   │   ├── NoteEditor.tsx   # Note editing interface
│   │   │   ├── NoteViewer.tsx   # Read-only note display
│   │   │   ├── NotesGrid.tsx    # Grid layout for notes
│   │   │   ├── NotePreview.tsx  # Quick note preview
│   │   │   └── NoteActions.tsx  # Note action buttons
│   │   │
│   │   ├── search/
│   │   │   ├── SearchBar.tsx    # Main search input
│   │   │   ├── SearchResults.tsx # Search results display
│   │   │   ├── SearchFilters.tsx # Advanced search filters
│   │   │   ├── SearchHistory.tsx # Recent searches
│   │   │   └── SavedSearches.tsx # Saved search queries
│   │   │
│   │   ├── tags/
│   │   │   ├── TagCloud.tsx     # Tag cloud visualization
│   │   │   ├── TagManager.tsx   # Tag management interface
│   │   │   ├── TagFilter.tsx    # Tag filtering component
│   │   │   └── TagStats.tsx     # Tag usage statistics
│   │   │
│   │   ├── auth/
│   │   │   ├── LoginForm.tsx    # Login form component
│   │   │   ├── SignupForm.tsx   # Registration form
│   │   │   ├── ForgotPasswordForm.tsx # Password reset form
│   │   │   └── AuthGuard.tsx    # Authentication wrapper
│   │   │
│   │   └── settings/
│   │       ├── ThemeSelector.tsx # Theme selection component
│   │       ├── ProfileForm.tsx  # Profile editing form
│   │       ├── PreferencesForm.tsx # User preferences
│   │       ├── DataExport.tsx   # Data export interface
│   │       └── SecuritySettings.tsx # Security preferences
│   │
│   └── providers/               # Context providers
│       ├── ThemeProvider.tsx    # Theme context provider
│       ├── AuthProvider.tsx     # Authentication provider
│       ├── ToastProvider.tsx    # Toast notifications provider
│       └── QueryProvider.tsx    # React Query provider
│
├── hooks/                       # Custom React hooks
│   ├── useAuth.ts              # Authentication hook
│   ├── useTheme.ts             # Theme management hook
│   ├── useLocalStorage.ts      # Local storage hook
│   ├── useDebounce.ts          # Debouncing hook
│   ├── useKeyboard.ts          # Keyboard navigation hook
│   ├── useClipboard.ts         # Clipboard operations hook
│   ├── useOnlineStatus.ts      # Network status hook
│   ├── usePrevious.ts          # Previous value tracking
│   ├── useToggle.ts            # Boolean state toggle
│   ├── useMediaQuery.ts        # Responsive breakpoints
│   ├── useClickOutside.ts      # Click outside detection
│   ├── useFocusTrap.ts         # Focus management
│   ├── useVirtualization.ts    # Virtual scrolling
│   ├── useInfiniteScroll.ts    # Infinite scrolling
│   └── data/                   # Data-specific hooks
│       ├── useNotes.ts         # Notes data management
│       ├── useSearch.ts        # Search functionality
│       ├── useTags.ts          # Tag management
│       ├── useFilters.ts       # Filtering logic
│       └── useUser.ts          # User data management
│
├── lib/                        # Utility libraries and configurations
│   ├── types/                  # TypeScript type definitions
│   │   ├── index.ts            # Main types export
│   │   ├── note.ts             # Note-related types
│   │   ├── user.ts             # User-related types
│   │   ├── auth.ts             # Authentication types
│   │   ├── api.ts              # API response types
│   │   ├── ui.ts               # UI component types
│   │   ├── theme.ts            # Theme types
│   │   └── database.ts         # Database schema types
│   │
│   ├── utils/                  # Utility functions
│   │   ├── index.ts            # Main utils export
│   │   ├── cn.ts               # Class name utility (clsx + tailwind-merge)
│   │   ├── format.ts           # Formatting utilities
│   │   ├── validation.ts       # Validation helpers
│   │   ├── crypto.ts           # Cryptography utilities
│   │   ├── date.ts             # Date manipulation
│   │   ├── string.ts           # String utilities
│   │   ├── array.ts            # Array utilities
│   │   ├── object.ts           # Object utilities
│   │   ├── url.ts              # URL utilities
│   │   └── storage.ts          # Storage utilities
│   │
│   ├── validation/             # Zod schemas and validation
│   │   ├── index.ts            # Main schemas export
│   │   ├── note.ts             # Note validation schemas
│   │   ├── user.ts             # User validation schemas
│   │   ├── auth.ts             # Authentication schemas
│   │   ├── search.ts           # Search validation schemas
│   │   └── settings.ts         # Settings schemas
│   │
│   ├── constants/              # Application constants
│   │   ├── index.ts            # Main constants export
│   │   ├── routes.ts           # Route definitions
│   │   ├── api.ts              # API endpoints
│   │   ├── theme.ts            # Theme constants
│   │   ├── storage.ts          # Storage keys
│   │   └── features.ts         # Feature flags
│   │
│   ├── storage/                # Data persistence layer
│   │   ├── index.ts            # Storage interface
│   │   ├── localStorage.ts     # Local storage implementation
│   │   ├── indexedDB.ts        # IndexedDB implementation
│   │   ├── memory.ts           # In-memory storage (testing)
│   │   └── api.ts              # API storage implementation
│   │
│   ├── api/                    # API client utilities
│   │   ├── index.ts            # Main API client
│   │   ├── client.ts           # HTTP client configuration
│   │   ├── notes.ts            # Notes API methods
│   │   ├── auth.ts             # Authentication API
│   │   ├── user.ts             # User API methods
│   │   ├── tags.ts             # Tags API methods
│   │   └── types.ts            # API-specific types
│   │
│   ├── auth/                   # Authentication utilities
│   │   ├── config.ts           # NextAuth configuration
│   │   ├── providers.ts        # Auth providers setup
│   │   ├── middleware.ts       # Auth middleware
│   │   ├── permissions.ts      # Permission checking
│   │   └── password.ts         # Password utilities
│   │
│   ├── db/                     # Database utilities (for full-stack)
│   │   ├── index.ts            # Database connection
│   │   ├── prisma.ts           # Prisma client setup
│   │   ├── migrations/         # Database migration files
│   │   └── seed.ts             # Database seeding
│   │
│   └── config/                 # Configuration files
│       ├── index.ts            # Main config export
│       ├── environment.ts      # Environment validation
│       ├── database.ts         # Database configuration
│       ├── auth.ts             # Authentication config
│       └── features.ts         # Feature toggles
│
├── stores/                     # State management (Zustand)
│   ├── index.ts               # Store setup and exports
│   ├── notesStore.ts          # Notes state management
│   ├── authStore.ts           # Authentication state
│   ├── uiStore.ts             # UI state (modals, sidebar, etc.)
│   ├── searchStore.ts         # Search state and history
│   ├── settingsStore.ts       # User settings and preferences
│   └── types.ts               # Store-related types
│
├── styles/                     # Additional styling
│   ├── globals.css            # Global CSS styles
│   ├── components.css         # Component-specific styles
│   ├── utilities.css          # Custom utility classes
│   └── print.css              # Print-specific styles
│
├── public/                     # Static assets
│   ├── favicon.ico            # Site favicon
│   ├── logo.svg               # Application logo
│   ├── manifest.json          # PWA manifest
│   ├── robots.txt             # Search engine directives
│   ├── sitemap.xml            # Site map
│   ├── icons/                 # Icon assets
│   │   ├── icon-192.png       # PWA icon (192x192)
│   │   ├── icon-512.png       # PWA icon (512x512)
│   │   └── apple-touch-icon.png # Apple touch icon
│   └── images/                # Static images
│       ├── placeholder.png    # Placeholder image
│       └── auth-bg.jpg        # Authentication background
│
├── __tests__/                  # Test files
│   ├── setup.ts               # Test setup and configuration
│   ├── utils/                 # Test utilities and helpers
│   │   ├── mockData.ts        # Mock data for testing
│   │   ├── testUtils.tsx      # Custom render functions
│   │   └── mockServices.ts    # Mocked services
│   ├── components/            # Component tests
│   │   ├── ui/                # UI component tests
│   │   ├── forms/             # Form component tests
│   │   ├── layout/            # Layout component tests
│   │   └── features/          # Feature component tests
│   ├── hooks/                 # Custom hook tests
│   ├── lib/                   # Utility function tests
│   ├── stores/                # Store tests
│   ├── pages/                 # Page/route tests
│   └── e2e/                   # End-to-end tests
│       ├── auth.spec.ts       # Authentication flows
│       ├── notes.spec.ts      # Note CRUD operations
│       ├── search.spec.ts     # Search functionality
│       └── accessibility.spec.ts # Accessibility tests
│
├── docs/                       # Documentation
│   ├── README.md              # Project overview
│   ├── CONTRIBUTING.md        # Contribution guidelines
│   ├── DEPLOYMENT.md          # Deployment instructions
│   ├── API.md                 # API documentation
│   ├── ARCHITECTURE.md        # Architecture overview
│   ├── TESTING.md             # Testing guide
│   └── CHANGELOG.md           # Version history
│
├── scripts/                    # Build and utility scripts
│   ├── build.js               # Custom build script
│   ├── deploy.js              # Deployment script
│   ├── seed-db.js             # Database seeding script
│   └── generate-types.js      # Type generation script
│
└── prisma/                     # Prisma ORM (for full-stack)
    ├── schema.prisma          # Database schema
    ├── migrations/            # Database migrations
    └── seed.ts                # Database seeding
```

## File Organization Principles

### 1. Naming Conventions

**Files and Folders:**
- Use kebab-case for file names: `note-editor.tsx`
- Use PascalCase for React components: `NoteEditor.tsx`
- Use camelCase for hooks and utilities: `useNotes.ts`
- Use lowercase for configuration files: `next.config.js`

**Components:**
- One component per file
- File name matches component name
- Index files for re-exports only

**Types:**
- Use PascalCase for interface/type names: `Note`, `UserPreferences`
- Use camelCase for properties: `createdAt`, `isArchived`
- Group related types in the same file

### 2. Import/Export Patterns

**Barrel Exports (index.ts files):**
```typescript
// components/ui/index.ts
export { Button } from './Button';
export { Input } from './Input';
export { Card } from './Card';
// ... other exports
```

**Absolute Imports:**
```typescript
// Use absolute imports for better maintainability
import { Button } from '@/components/ui';
import { useNotes } from '@/hooks/data';
import { Note } from '@/lib/types';
```

**Import Order:**
```typescript
// 1. External libraries
import React from 'react';
import { useRouter } from 'next/navigation';

// 2. Internal components
import { Button } from '@/components/ui';
import { NoteCard } from '@/components/features/notes';

// 3. Hooks and utilities
import { useNotes } from '@/hooks/data';
import { cn } from '@/lib/utils';

// 4. Types
import type { Note } from '@/lib/types';
```

### 3. Component Structure

**Standard Component Template:**
```typescript
// components/features/notes/NoteCard.tsx
import React from 'react';
import { Card } from '@/components/ui';
import { formatDate } from '@/lib/utils';
import type { Note } from '@/lib/types';

interface NoteCardProps {
  note: Note;
  onSelect?: (note: Note) => void;
  isSelected?: boolean;
  className?: string;
}

export function NoteCard({ 
  note, 
  onSelect, 
  isSelected = false, 
  className 
}: NoteCardProps) {
  const handleClick = () => {
    onSelect?.(note);
  };

  return (
    <Card 
      className={cn(
        'cursor-pointer transition-colors',
        isSelected && 'ring-2 ring-primary',
        className
      )}
      onClick={handleClick}
    >
      <h3 className="font-semibold">{note.title}</h3>
      <p className="text-sm text-muted-foreground line-clamp-3">
        {note.content}
      </p>
      <div className="flex justify-between items-center mt-2 text-xs text-muted-foreground">
        <time>{formatDate(note.updatedAt)}</time>
        <span>{note.metadata.wordCount} words</span>
      </div>
    </Card>
  );
}

// Add display name for debugging
NoteCard.displayName = 'NoteCard';
```

### 4. Hook Structure

**Custom Hook Template:**
```typescript
// hooks/data/useNotes.ts
import { useState, useEffect, useCallback } from 'react';
import { notesApi } from '@/lib/api';
import type { Note, FindNotesOptions } from '@/lib/types';

interface UseNotesReturn {
  notes: Note[];
  isLoading: boolean;
  error: string | null;
  refetch: () => Promise<void>;
  createNote: (input: CreateNoteInput) => Promise<Note>;
  updateNote: (id: string, input: UpdateNoteInput) => Promise<Note>;
  deleteNote: (id: string) => Promise<void>;
}

export function useNotes(options: FindNotesOptions = {}): UseNotesReturn {
  const [notes, setNotes] = useState<Note[]>([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const fetchNotes = useCallback(async () => {
    setIsLoading(true);
    setError(null);
    
    try {
      const result = await notesApi.findAll(options);
      if (result.data) {
        setNotes(result.data.notes);
      } else {
        setError(result.error || 'Failed to fetch notes');
      }
    } catch (err) {
      setError('Network error');
    } finally {
      setIsLoading(false);
    }
  }, [options]);

  useEffect(() => {
    fetchNotes();
  }, [fetchNotes]);

  const createNote = useCallback(async (input: CreateNoteInput) => {
    const result = await notesApi.create(input);
    if (result.data) {
      setNotes(prev => [result.data!, ...prev]);
      return result.data;
    }
    throw new Error(result.error || 'Failed to create note');
  }, []);

  // ... other methods

  return {
    notes,
    isLoading,
    error,
    refetch: fetchNotes,
    createNote,
    updateNote,
    deleteNote
  };
}
```

### 5. API Route Structure

**API Route Template:**
```typescript
// app/api/notes/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod';
import { getServerSession } from 'next-auth';
import { authOptions } from '@/lib/auth/config';
import { notesService } from '@/lib/services';
import { createNoteSchema } from '@/lib/validation';

export async function GET(request: NextRequest) {
  try {
    const session = await getServerSession(authOptions);
    if (!session?.user) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }

    const { searchParams } = new URL(request.url);
    const options = {
      searchTerm: searchParams.get('search') || undefined,
      tags: searchParams.getAll('tags'),
      page: parseInt(searchParams.get('page') || '1'),
      limit: parseInt(searchParams.get('limit') || '20')
    };

    const result = await notesService.findAll(session.user.id, options);
    return NextResponse.json(result);
  } catch (error) {
    console.error('GET /api/notes error:', error);
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    );
  }
}

export async function POST(request: NextRequest) {
  try {
    const session = await getServerSession(authOptions);
    if (!session?.user) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }

    const body = await request.json();
    const validatedData = createNoteSchema.parse(body);
    
    const note = await notesService.create(session.user.id, validatedData);
    return NextResponse.json(note, { status: 201 });
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json(
        { error: 'Validation error', details: error.errors },
        { status: 400 }
      );
    }
    
    console.error('POST /api/notes error:', error);
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    );
  }
}
```

## Configuration Files

### package.json Scripts
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "lint:fix": "next lint --fix",
    "type-check": "tsc --noEmit",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:e2e": "playwright test",
    "db:generate": "prisma generate",
    "db:push": "prisma db push",
    "db:migrate": "prisma migrate dev",
    "db:seed": "tsx prisma/seed.ts",
    "analyze": "ANALYZE=true npm run build"
  }
}
```

### Environment Variables Template (.env.example)
```bash
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/prime_notes"

# Authentication
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key-here"

# OAuth Providers (optional)
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""

# Feature Flags
NEXT_PUBLIC_ENABLE_ANALYTICS=false
NEXT_PUBLIC_ENABLE_PWA=true

# Development
NODE_ENV="development"
```

This project structure template provides a comprehensive foundation for building a professional note-taking application while maintaining clean organization, type safety, and scalability. Each folder and file has a specific purpose and follows established conventions for Next.js and React development.