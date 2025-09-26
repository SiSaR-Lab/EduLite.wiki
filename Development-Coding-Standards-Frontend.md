# 🎨 Frontend Coding Standards

> **Beautiful, accessible code that works on every device - from the latest iPhone to a 5-year-old Android phone on 2G**

## 🎯 Why These Standards Matter

Our frontend serves students globally, which means our code must:

- **Load fast** on 2G networks (50 kbps)
- **Work everywhere** from old phones to new laptops
- **Be accessible** for all abilities and languages
- **Stay maintainable** for contributors worldwide

**Our Goal**: Write React code so clean that a student contributor can understand it quickly and users on slow connections never wait.

---

## 📋 Table of Contents

- [Project Structure](#project-structure)
- [React Components](#react-components)
- [TypeScript Guidelines](#typescript-guidelines)
- [State Management](#state-management)
- [Styling with Tailwind](#styling-with-tailwind)
- [Performance](#performance)
- [Accessibility](#accessibility)
- [Internationalization](#internationalization)
- [Testing](#testing)
- [Code Quality](#code-quality)

---

## 🏗️ Project Structure

### Directory Organization

```
Frontend/EduLiteFrontend/
├── src/
│   ├── components/           # Reusable UI components
│   │   ├── common/          # Shared components (Button, Input, etc.)
│   │   ├── layout/          # Layout components (Header, Footer)
│   │   └── features/        # Feature-specific components
│   ├── pages/               # Page components (routes)
│   ├── hooks/               # Custom React hooks
│   ├── utils/               # Helper functions
│   ├── services/            # API calls and external services
│   ├── contexts/            # React Context providers
│   ├── i18n/                # Translations
│   │   └── locales/         # Language JSON files
│   ├── assets/              # Images, fonts, static files
│   ├── styles/              # Global styles (if any)
│   ├── App.jsx              # Main app component
│   └── main.jsx            # Entry point
└── public/                  # Static public files
```

### File Naming Conventions

```javascript
// Components: PascalCase
UserProfile.jsx      // JavaScript component
UserProfile.tsx      // TypeScript component
StudyTimer.jsx
NotificationBadge.tsx

// Hooks: camelCase with 'use' prefix
useAuth.js           // JavaScript hook
useAuth.ts           // TypeScript hook
useFetch.ts
useLocalStorage.ts

// Utils: camelCase
formatDate.js        // JavaScript utility
formatDate.ts        // TypeScript utility
validateEmail.ts
calculateProgress.ts

// Constants: SCREAMING_SNAKE_CASE
API_ENDPOINTS.js     // JavaScript constants
API_ENDPOINTS.ts     // TypeScript constants
COLOR_SCHEMES.ts
STUDY_STATUS.ts

// Types: PascalCase with .types.ts extension
User.types.ts
Course.types.ts
Assignment.types.ts
```

---

## ⚛️ React Components

### Component Structure

```jsx
// components/common/Button.jsx

import { forwardRef } from 'react';
import { useTranslation } from 'react-i18next';
import PropTypes from 'prop-types';

/**
 * Reusable button component with multiple variants.
 * 
 * @example
 * <Button variant="primary" size="large" onClick={handleClick}>
 *   Submit Assignment
 * </Button>
 */
const Button = forwardRef(({ 
  children,
  variant = 'primary',
  size = 'medium',
  disabled = false,
  loading = false,
  fullWidth = false,
  onClick,
  className = '',
  ...props 
}, ref) => {
  const { t } = useTranslation();
  
  // Variant styles
  const variants = {
    primary: 'bg-blue-500 hover:bg-blue-600 text-white',
    secondary: 'bg-gray-500 hover:bg-gray-600 text-white',
    danger: 'bg-red-500 hover:bg-red-600 text-white',
    ghost: 'bg-transparent hover:bg-gray-100 text-gray-700 dark:text-gray-300'
  };
  
  // Size styles
  const sizes = {
    small: 'px-3 py-1 text-sm',
    medium: 'px-4 py-2',
    large: 'px-6 py-3 text-lg'
  };
  
  return (
    <button
      ref={ref}
      onClick={onClick}
      disabled={disabled || loading}
      className={`
        ${variants[variant]}
        ${sizes[size]}
        ${fullWidth ? 'w-full' : ''}
        ${disabled ? 'opacity-50 cursor-not-allowed' : ''}
        rounded-lg font-medium transition-colors duration-200
        focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500
        ${className}
      `}
      {...props}
    >
      {loading ? (
        <span className="flex items-center justify-center">
          <svg className="animate-spin h-4 w-4 mr-2" viewBox="0 0 24 24">
            <circle 
              className="opacity-25" 
              cx="12" cy="12" r="10" 
              stroke="currentColor" 
              strokeWidth="4"
            />
            <path 
              className="opacity-75" 
              fill="currentColor" 
              d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z"
            />
          </svg>
          {t('common.loading')}
        </span>
      ) : children}
    </button>
  );
});

Button.displayName = 'Button';

Button.propTypes = {
  children: PropTypes.node.isRequired,
  variant: PropTypes.oneOf(['primary', 'secondary', 'danger', 'ghost']),
  size: PropTypes.oneOf(['small', 'medium', 'large']),
  disabled: PropTypes.bool,
  loading: PropTypes.bool,
  fullWidth: PropTypes.bool,
  onClick: PropTypes.func,
  className: PropTypes.string,
};

export default Button;
```

### Component Best Practices

#### 1. Keep Components Small and Focused

```jsx
// ❌ BAD: Everything in one component
function UserDashboard() {
  // 500 lines of mixed concerns...
  return (
    <div>
      {/* User info, notifications, courses, friends, settings... */}
    </div>
  );
}

// ✅ GOOD: Separated concerns
function UserDashboard() {
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
      <UserInfo />
      <NotificationPanel />
      <CourseList />
      <FriendActivity />
    </div>
  );
}
```

#### 2. Use Custom Hooks for Logic

```jsx
// ❌ BAD: Logic mixed with UI
function AssignmentList() {
  const [assignments, setAssignments] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    fetch('/api/assignments')
      .then(res => res.json())
      .then(data => {
        setAssignments(data);
        setLoading(false);
      })
      .catch(err => {
        setError(err);
        setLoading(false);
      });
  }, []);
  
  // UI code...
}

// ✅ GOOD: Logic extracted to custom hook
function useAssignments() {
  const [assignments, setAssignments] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    fetchAssignments()
      .then(setAssignments)
      .catch(setError)
      .finally(() => setLoading(false));
  }, []);
  
  return { assignments, loading, error };
}

function AssignmentList() {
  const { assignments, loading, error } = useAssignments();
  
  // Clean UI code
  if (loading) return <LoadingSpinner />;
  if (error) return <ErrorMessage error={error} />;
  
  return <AssignmentGrid assignments={assignments} />;
}
```

#### 3. Props Documentation

```jsx
/**
 * StudyTimer component for tracking study sessions.
 * 
 * @param {Object} props
 * @param {number} props.initialTime - Starting time in seconds
 * @param {Function} props.onComplete - Callback when timer completes
 * @param {boolean} props.autoStart - Whether to start automatically
 * @param {string} props.className - Additional CSS classes
 * 
 * @example
 * <StudyTimer 
 *   initialTime={1800} 
 *   onComplete={() => alert('Break time!')}
 *   autoStart
 * />
 */
function StudyTimer({ initialTime = 0, onComplete, autoStart = false, className }) {
  // Component implementation
}
```

---

## 🔷 TypeScript Guidelines

### Why TypeScript for EduLite

TypeScript helps us build reliable software for students in challenging environments:

- **Catch errors at build time** - Not when students are trying to submit assignments
- **Better collaboration** - Types document how components work for our global team
- **Safer refactoring** - Change code confidently without breaking features
- **IDE support** - Autocomplete helps new contributors work faster

### Migration Strategy

We're gradually migrating to TypeScript. Both `.jsx` and `.tsx` files are welcome:

```typescript
// tsconfig.json configuration
{
  "compilerOptions": {
    "allowJs": true,        // JavaScript files still work
    "strict": true,          // Catch more errors
    "jsx": "react-jsx",      // React 17+ JSX transform
    "target": "ES2020"       // Modern JavaScript features
  }
}
```

### Component Types

#### JavaScript Component (PropTypes)
```jsx
// Button.jsx - Still valid and supported
import PropTypes from 'prop-types';

const Button = ({ children, onClick, type = 'primary' }) => {
  return <button onClick={onClick}>{children}</button>;
};

Button.propTypes = {
  children: PropTypes.node.isRequired,
  onClick: PropTypes.func,
  type: PropTypes.oneOf(['primary', 'secondary'])
};
```

#### TypeScript Component (Type Interface)
```tsx
// Button.tsx - Preferred for new components
import React, { ReactNode, MouseEventHandler } from 'react';

interface ButtonProps {
  children: ReactNode;
  onClick?: MouseEventHandler<HTMLButtonElement>;
  type?: 'primary' | 'secondary';
}

const Button: React.FC<ButtonProps> = ({
  children,
  onClick,
  type = 'primary'
}) => {
  return <button onClick={onClick}>{children}</button>;
};
```

### API Type Definitions

Define types for backend responses to catch mismatches early:

```typescript
// types/api.types.ts
export interface User {
  id: number;
  username: string;
  email: string;
  is_active: boolean;
  created_at: string;  // ISO date string
}

export interface Course {
  id: number;
  title: string;
  instructor: User;
  students: number[];  // Array of user IDs
  capacity: number;
}

export interface ApiResponse<T> {
  data: T;
  status: number;
  message?: string;
}
```

### Common Type Patterns

#### State with TypeScript
```typescript
// Simple state types
const [count, setCount] = useState<number>(0);
const [name, setName] = useState<string>('');
const [students, setStudents] = useState<User[]>([]);

// Complex state
interface FormData {
  username: string;
  email: string;
  password: string;
  errors?: Record<string, string>;
}

const [formData, setFormData] = useState<FormData>({
  username: '',
  email: '',
  password: ''
});
```

#### Event Handlers
```typescript
// Form events
const handleSubmit = (e: React.FormEvent<HTMLFormElement>): void => {
  e.preventDefault();
  // Handle submission
};

// Input changes
const handleChange = (e: React.ChangeEvent<HTMLInputElement>): void => {
  const { name, value } = e.target;
  setFormData(prev => ({ ...prev, [name]: value }));
};
```

#### Custom Hooks
```typescript
// Custom hook with TypeScript
function useApi<T>(url: string): {
  data: T | null;
  loading: boolean;
  error: Error | null;
} {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false));
  }, [url]);

  return { data, loading, error };
}
```

### TypeScript Best Practices

#### 1. Avoid 'any' Type
```typescript
// ❌ BAD: Loses type safety
const data: any = fetchData();

// ✅ GOOD: Use specific types or unknown
const data: User = fetchData();
// or
const data: unknown = fetchData();
```

#### 2. Let TypeScript Infer When Possible
```typescript
// ❌ Unnecessary annotation
const name: string = 'Ahmed';
const count: number = 0;

// ✅ Let TypeScript infer
const name = 'Ahmed';  // TypeScript knows it's string
const count = 0;        // TypeScript knows it's number
```

#### 3. Use Utility Types
```typescript
// Partial - make all properties optional
type PartialUser = Partial<User>;

// Pick - select specific properties
type UserName = Pick<User, 'username' | 'email'>;

// Omit - exclude properties
type PublicUser = Omit<User, 'password'>;
```

#### 4. Type Guards for Runtime Safety
```typescript
// Check if value is a specific type
function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'username' in value &&
    'email' in value
  );
}

// Usage
const data = await fetchData();
if (isUser(data)) {
  console.log(data.username); // TypeScript knows data is User
}
```

### Resources

- [Frontend TypeScript Guide](/Frontend-TypeScript-Guide) - 30-minute tutorial
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)

---

## 📊 State Management

### Local State

```jsx
// Simple state for UI elements
function SearchBar() {
  const [query, setQuery] = useState('');
  const [isOpen, setIsOpen] = useState(false);
  
  return (
    <div className="relative">
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        onFocus={() => setIsOpen(true)}
      />
      {isOpen && query && <SearchResults query={query} />}
    </div>
  );
}
```

### Context for Global State

```jsx
// contexts/AuthContext.jsx
import { createContext, useContext, useState, useEffect } from 'react';

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    // Check stored auth token
    checkAuthStatus()
      .then(setUser)
      .finally(() => setLoading(false));
  }, []);
  
  const login = async (credentials) => {
    const user = await loginAPI(credentials);
    setUser(user);
    return user;
  };
  
  const logout = () => {
    logoutAPI();
    setUser(null);
  };
  
  return (
    <AuthContext.Provider value={{ user, login, logout, loading }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
}
```

### Form State Management

```jsx
// Use controlled components with validation
function RegistrationForm() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    confirmPassword: ''
  });
  
  const [errors, setErrors] = useState({});
  
  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({ ...prev, [name]: value }));
    
    // Clear error when user types
    if (errors[name]) {
      setErrors(prev => ({ ...prev, [name]: '' }));
    }
  };
  
  const validate = () => {
    const newErrors = {};
    
    if (!formData.username) {
      newErrors.username = 'Username is required';
    }
    
    if (!formData.email.includes('@')) {
      newErrors.email = 'Please enter a valid email';
    }
    
    if (formData.password.length < 8) {
      newErrors.password = 'Password must be at least 8 characters';
    }
    
    if (formData.password !== formData.confirmPassword) {
      newErrors.confirmPassword = 'Passwords do not match';
    }
    
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };
  
  const handleSubmit = (e) => {
    e.preventDefault();
    if (validate()) {
      // Submit form
    }
  };
  
  return (
    <form onSubmit={handleSubmit}>
      {/* Form fields */}
    </form>
  );
}
```

---

## 🎨 Styling with Tailwind

### Component Styling Pattern

```jsx
// Use Tailwind classes with clear organization
function Card({ children, variant = 'default' }) {
  const baseStyles = `
    rounded-lg p-6 transition-all duration-200
    backdrop-blur-xl
  `;
  
  const variants = {
    default: `
      bg-white/80 dark:bg-gray-800/80
      border border-gray-200 dark:border-gray-700
      shadow-sm hover:shadow-md
    `,
    elevated: `
      bg-white dark:bg-gray-800
      shadow-lg hover:shadow-xl
      transform hover:-translate-y-0.5
    `,
    glass: `
      bg-white/30 dark:bg-gray-800/30
      border border-white/20 dark:border-gray-700/20
      backdrop-blur-md
    `
  };
  
  return (
    <div className={`${baseStyles} ${variants[variant]}`}>
      {children}
    </div>
  );
}
```

### Responsive Design

```jsx
// Mobile-first responsive design
function CourseGrid({ courses }) {
  return (
    <div className="
      grid gap-4
      grid-cols-1           // Mobile: 1 column
      sm:grid-cols-2        // Small: 2 columns
      lg:grid-cols-3        // Large: 3 columns
      xl:grid-cols-4        // Extra large: 4 columns
    ">
      {courses.map(course => (
        <CourseCard key={course.id} course={course} />
      ))}
    </div>
  );
}
```

### Dark Mode Support

```jsx
// Always include dark mode classes
function StatusBadge({ status }) {
  const statusStyles = {
    online: 'bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-200',
    offline: 'bg-gray-100 text-gray-800 dark:bg-gray-900 dark:text-gray-200',
    studying: 'bg-blue-100 text-blue-800 dark:bg-blue-900 dark:text-blue-200',
  };
  
  return (
    <span className={`
      px-2 py-1 rounded-full text-xs font-medium
      ${statusStyles[status]}
    `}>
      {status}
    </span>
  );
}
```

### RTL Support

```jsx
// Use logical properties for RTL support
function MessageBubble({ message, isOwn }) {
  return (
    <div className={`
      flex ${isOwn ? 'justify-end' : 'justify-start'}
    `}>
      <div className={`
        max-w-xs px-4 py-2 rounded-lg
        ${isOwn 
          ? 'bg-blue-500 text-white ms-auto' 
          : 'bg-gray-200 dark:bg-gray-700 me-auto'
        }
      `}>
        {message}
      </div>
    </div>
  );
}
```

---

## ⚡ Performance

### Code Splitting

```jsx
// Lazy load heavy components
import { lazy, Suspense } from 'react';

const VideoPlayer = lazy(() => import('./components/VideoPlayer'));
const PDFViewer = lazy(() => import('./components/PDFViewer'));
const CodeEditor = lazy(() => import('./components/CodeEditor'));

function LessonContent({ type, content }) {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      {type === 'video' && <VideoPlayer src={content} />}
      {type === 'pdf' && <PDFViewer file={content} />}
      {type === 'code' && <CodeEditor initialCode={content} />}
    </Suspense>
  );
}
```

### Image Optimization

```jsx
// Progressive image loading
function OptimizedImage({ src, alt, className }) {
  const [isLoaded, setIsLoaded] = useState(false);
  const [error, setError] = useState(false);
  
  return (
    <div className={`relative ${className}`}>
      {!isLoaded && (
        <div className="absolute inset-0 bg-gray-200 dark:bg-gray-700 animate-pulse" />
      )}
      
      <img
        src={src}
        alt={alt}
        loading="lazy"
        onLoad={() => setIsLoaded(true)}
        onError={() => setError(true)}
        className={`
          transition-opacity duration-300
          ${isLoaded ? 'opacity-100' : 'opacity-0'}
        `}
      />
      
      {error && (
        <div className="absolute inset-0 flex items-center justify-center bg-gray-100 dark:bg-gray-800">
          <span className="text-gray-500">{alt}</span>
        </div>
      )}
    </div>
  );
}
```

### Memoization

```jsx
// Memoize expensive computations
import { useMemo, memo } from 'react';

const ExpensiveList = memo(function ExpensiveList({ items, filter }) {
  const filteredItems = useMemo(() => {
    console.log('Filtering items...');
    return items.filter(item => 
      item.name.toLowerCase().includes(filter.toLowerCase())
    );
  }, [items, filter]);
  
  return (
    <ul>
      {filteredItems.map(item => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
});
```

### Debouncing

```jsx
// Debounce expensive operations
import { useState, useCallback } from 'react';
import { debounce } from '../utils/debounce';

function SearchInput({ onSearch }) {
  const [value, setValue] = useState('');
  
  // Debounce search API calls
  const debouncedSearch = useCallback(
    debounce((query) => {
      onSearch(query);
    }, 300),
    [onSearch]
  );
  
  const handleChange = (e) => {
    const newValue = e.target.value;
    setValue(newValue);
    debouncedSearch(newValue);
  };
  
  return (
    <input
      type="search"
      value={value}
      onChange={handleChange}
      placeholder="Search..."
      className="w-full px-4 py-2 rounded-lg"
    />
  );
}
```

---

## ♿ Accessibility

### ARIA Labels and Roles

```jsx
// Proper ARIA attributes
function Modal({ isOpen, onClose, title, children }) {
  useEffect(() => {
    if (isOpen) {
      // Trap focus in modal
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = 'unset';
    }
    
    return () => {
      document.body.style.overflow = 'unset';
    };
  }, [isOpen]);
  
  if (!isOpen) return null;
  
  return (
    <div
      role="dialog"
      aria-modal="true"
      aria-labelledby="modal-title"
      className="fixed inset-0 z-50 flex items-center justify-center"
    >
      <div
        className="absolute inset-0 bg-black/50"
        onClick={onClose}
        aria-hidden="true"
      />
      
      <div className="relative bg-white dark:bg-gray-800 rounded-lg p-6 max-w-md w-full">
        <h2 id="modal-title" className="text-xl font-semibold mb-4">
          {title}
        </h2>
        
        <button
          onClick={onClose}
          aria-label="Close modal"
          className="absolute top-4 right-4 p-2 hover:bg-gray-100 dark:hover:bg-gray-700 rounded"
        >
          <span aria-hidden="true">×</span>
        </button>
        
        {children}
      </div>
    </div>
  );
}
```

### Keyboard Navigation

```jsx
// Support keyboard navigation
function Dropdown({ options, value, onChange }) {
  const [isOpen, setIsOpen] = useState(false);
  const [focusedIndex, setFocusedIndex] = useState(-1);
  
  const handleKeyDown = (e) => {
    switch (e.key) {
      case 'Escape':
        setIsOpen(false);
        break;
        
      case 'ArrowDown':
        e.preventDefault();
        if (!isOpen) {
          setIsOpen(true);
        } else {
          setFocusedIndex(prev => 
            prev < options.length - 1 ? prev + 1 : 0
          );
        }
        break;
        
      case 'ArrowUp':
        e.preventDefault();
        setFocusedIndex(prev => 
          prev > 0 ? prev - 1 : options.length - 1
        );
        break;
        
      case 'Enter':
        e.preventDefault();
        if (focusedIndex >= 0) {
          onChange(options[focusedIndex]);
          setIsOpen(false);
        }
        break;
    }
  };
  
  return (
    <div className="relative" onKeyDown={handleKeyDown}>
      <button
        aria-haspopup="listbox"
        aria-expanded={isOpen}
        onClick={() => setIsOpen(!isOpen)}
        className="w-full px-4 py-2 text-left"
      >
        {value || 'Select option'}
      </button>
      
      {isOpen && (
        <ul
          role="listbox"
          className="absolute top-full left-0 right-0 mt-1 bg-white dark:bg-gray-800 rounded-lg shadow-lg"
        >
          {options.map((option, index) => (
            <li
              key={option.value}
              role="option"
              aria-selected={option.value === value}
              onClick={() => {
                onChange(option);
                setIsOpen(false);
              }}
              className={`
                px-4 py-2 cursor-pointer
                ${index === focusedIndex ? 'bg-blue-100 dark:bg-blue-900' : ''}
                ${option.value === value ? 'font-semibold' : ''}
              `}
            >
              {option.label}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

### Focus Management

```jsx
// Manage focus for accessibility
function AlertDialog({ isOpen, onClose, onConfirm, message }) {
  const cancelRef = useRef();
  
  useEffect(() => {
    if (isOpen && cancelRef.current) {
      cancelRef.current.focus();
    }
  }, [isOpen]);
  
  return (
    <Dialog isOpen={isOpen} onClose={onClose}>
      <p className="mb-4">{message}</p>
      
      <div className="flex gap-2 justify-end">
        <Button
          ref={cancelRef}
          variant="ghost"
          onClick={onClose}
        >
          Cancel
        </Button>
        <Button
          variant="danger"
          onClick={onConfirm}
        >
          Confirm
        </Button>
      </div>
    </Dialog>
  );
}
```

---

## 🌍 Internationalization

### Translation Setup

```jsx
// Always use translation keys
import { useTranslation } from 'react-i18next';

function WelcomeMessage({ userName }) {
  const { t, i18n } = useTranslation();
  
  return (
    <div className="text-center">
      <h1 className="text-2xl font-bold mb-2">
        {t('welcome.title', { name: userName })}
      </h1>
      <p className="text-gray-600 dark:text-gray-400">
        {t('welcome.subtitle')}
      </p>
      
      <div className="mt-4">
        <LanguageSwitcher currentLang={i18n.language} />
      </div>
    </div>
  );
}
```

### Translation Files

```json
// i18n/locales/en.json
{
  "welcome": {
    "title": "Welcome back, {{name}}!",
    "subtitle": "Ready to continue learning?"
  },
  "common": {
    "loading": "Loading...",
    "error": "Something went wrong",
    "retry": "Try again",
    "save": "Save",
    "cancel": "Cancel",
    "delete": "Delete",
    "edit": "Edit"
  },
  "validation": {
    "required": "This field is required",
    "email": "Please enter a valid email",
    "minLength": "Must be at least {{min}} characters",
    "maxLength": "Must be less than {{max}} characters"
  }
}
```

### Pluralization

```jsx
function NotificationCount({ count }) {
  const { t } = useTranslation();
  
  return (
    <span className="text-sm text-gray-600">
      {t('notifications.count', { count })}
    </span>
  );
}

// In translation file:
{
  "notifications": {
    "count_zero": "No notifications",
    "count_one": "1 notification",
    "count_other": "{{count}} notifications"
  }
}
```

---

## 🧪 Testing

No Framework for Testing yet. Perhaps Vitest? TODO: Look into Vitest or Jest

---

## 📝 Code Quality

### ESLint Configuration

```javascript
// .eslintrc.js
module.exports = {
  extends: [
    'eslint:recommended',
    'plugin:react/recommended',
    'plugin:react-hooks/recommended',
    'plugin:jsx-a11y/recommended'
  ],
  rules: {
    'react/prop-types': 'warn',
    'react/jsx-uses-react': 'off',
    'react/react-in-jsx-scope': 'off',
    'jsx-a11y/anchor-is-valid': 'warn',
    'no-console': ['warn', { allow: ['warn', 'error'] }],
    'no-unused-vars': ['error', { argsIgnorePattern: '^_' }]
  }
};
```

### Import Organization

```jsx
// Organize imports consistently

// 1. React imports
import { useState, useEffect, useCallback } from 'react';

// 2. Third-party libraries
import { useTranslation } from 'react-i18next';
import { format } from 'date-fns';
import axios from 'axios';

// 3. Internal imports - absolute paths
import { useAuth } from '@/contexts/AuthContext';
import { Button, Input, Card } from '@/components/common';

// 4. Internal imports - relative paths
import StudyTimer from './StudyTimer';
import './styles.css';
```

### Comments and Documentation

```jsx
// Good comments explain WHY, not WHAT

// ❌ BAD: Increment counter
counter++;

// ✅ GOOD: Increment retry counter - users on 2G often need 
// 3-5 attempts due to packet loss
counter++;

// ✅ GOOD: Complex business logic explanation
// Students in conflict zones might lose internet for days.
// We keep their work in localStorage for 30 days instead 
// of the default 7 to ensure they don't lose progress.
const OFFLINE_CACHE_DURATION = 30 * 24 * 60 * 60 * 1000;
```

### Error Boundaries

```jsx
// Graceful error handling
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }
  
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error, errorInfo) {
    // Log to error reporting service
    console.error('ErrorBoundary caught:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return (
        <div className="min-h-screen flex items-center justify-center">
          <Card variant="elevated" className="max-w-md">
            <h2 className="text-xl font-semibold mb-4">
              Oops! Something went wrong
            </h2>
            <p className="text-gray-600 dark:text-gray-400 mb-4">
              We're sorry for the inconvenience. Please try refreshing the page.
            </p>
            <Button onClick={() => window.location.reload()}>
              Refresh Page
            </Button>
          </Card>
        </div>
      );
    }
    
    return this.props.children;
  }
}
```

---

## 🎯 Summary

Following these standards ensures:

1. **Performance** - Fast loading on slow networks
2. **Accessibility** - Usable by everyone
3. **Maintainability** - Easy for global team
4. **Reliability** - Works in all conditions
5. **User Experience** - Delightful to use

### Remember

- **Component first** - Think in reusable pieces
- **Performance matters** - Every KB counts on 2G
- **Accessibility always** - No student left behind
- **Test everything** - Students depend on us
- **Document clearly** - Help the next contributor

---

*These standards evolve with our community. Suggest improvements via pull request!*

> 💚 **Beautiful code isn't just about aesthetics - it's about creating interfaces that work for a student in rural Sudan on a 2G connection just as well as they work in a Toronto university. When we code with empathy, we code for everyone.**