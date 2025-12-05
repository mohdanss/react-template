# React + Vite Project Structure Guide

**Version:** 1.0.0  
**Last Updated:** December 2025  
**For:** TypeScript/JavaScript React Projects

---

## Table of Contents

1. [Overview](#overview)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Configuration Files](#configuration-files)
5. [Architecture Patterns](#architecture-patterns)
6. [Component Organization](#component-organization)
7. [State Management](#state-management)
8. [Service Layer](#service-layer)
9. [Routing](#routing)
10. [Styling Guidelines](#styling-guidelines)
11. [Testing Setup](#testing-setup)
12. [Development Workflow](#development-workflow)
13. [Best Practices](#best-practices)
14. [Scripts & Commands](#scripts--commands)

---

## Overview

This guide provides a comprehensive structural template for building scalable React applications with Vite, Redux Toolkit, and Tailwind CSS. It's designed for TypeScript projects but can be adapted for JavaScript by removing type annotations.

### Key Principles

- **Atomic Design Pattern**: Components organized from atoms → molecules → compounds → pages
- **Feature-based State Management**: Redux slices organized by domain/feature
- **Service Layer Abstraction**: All API calls centralized in service files
- **Path Aliases**: Clean imports using `@` prefixes
- **Consistent Code Style**: ESLint + Prettier with import ordering

---

## Tech Stack

### Core

- **React 18.3+** - UI library
- **Vite 7+** - Build tool and dev server
- **TypeScript 5+** - Type safety (or JavaScript with JSDoc)

### State Management

- **Redux Toolkit 2.3+** - State management with modern patterns
- **React Redux 9+** - React bindings for Redux

### Routing

- **React Router DOM 6+** - Client-side routing

### Styling

- **Tailwind CSS 3.4+** - Utility-first CSS framework
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixing

### HTTP Client

- **Axios 1.7+** - Promise-based HTTP client

### UI/UX Libraries

- **Lucide React** - Icon library
- **React Hot Toast** - Toast notifications
- **Chart.js + React-Chartjs-2** - Data visualization

### Testing

- **Jest 30+** - Testing framework
- **Jest Environment JSDOM** - DOM testing environment
- **@testing-library/react** - React component testing utilities

### Code Quality

- **ESLint 9+** - Linting
- **Prettier 3+** - Code formatting
- **eslint-plugin-simple-import-sort** - Import organization

---

## Project Structure

```
project-root/
├── public/                      # Static assets
│   ├── manifest.json           # PWA manifest
│   └── favicon.ico             # Favicon
│
├── src/
│   ├── assets/                 # Asset files (images, icons, fonts)
│   │   ├── index.ts
│   │   ├── images/
│   │   │   ├── index.ts
│   │   │   ├── icons/
│   │   │   └── logo/
│   │   └── fonts/
│   │
│   ├── components/             # React components (Atomic Design)
│   │   ├── atoms/              # Basic building blocks
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Spinner.tsx
│   │   │   ├── Select.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── molecules/          # Simple component combinations
│   │   │   ├── FormField.tsx
│   │   │   ├── SearchBar.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── compounds/          # Complex reusable components
│   │   │   ├── Header/
│   │   │   │   └── index.tsx
│   │   │   ├── SideBar/
│   │   │   │   ├── index.tsx
│   │   │   │   ├── styles.ts
│   │   │   │   ├── components/
│   │   │   │   └── data/
│   │   │   ├── DataTable/
│   │   │   ├── Layout/
│   │   │   ├── Pagination/
│   │   │   └── index.ts
│   │   │
│   │   └── pages/              # Page-level components
│   │       ├── index.ts
│   │       ├── HomePage/
│   │       │   ├── index.tsx
│   │       │   └── components/  # Page-specific components
│   │       │       ├── HeroSection.tsx
│   │       │       └── StatsCard.tsx
│   │       ├── DashboardPage/
│   │       └── ErrorPage/
│   │
│   ├── hooks/                  # Custom React hooks
│   │   ├── index.ts
│   │   ├── useAuth.ts
│   │   ├── useDebounce.ts
│   │   └── useLocalStorage.ts
│   │
│   ├── routes/                 # Routing configuration
│   │   ├── index.ts
│   │   ├── AppRoutes.tsx
│   │   ├── ProtectedRoute.tsx
│   │   └── routes.config.ts
│   │
│   ├── services/               # API service layer
│   │   ├── index.ts
│   │   ├── api.config.ts       # Axios instance & config
│   │   ├── auth.service.ts
│   │   └── product.service.ts
│   │
│   ├── store/                  # Redux store
│   │   ├── redux.ts            # Store configuration
│   │   ├── auth/
│   │   │   └── authSlice.ts
│   │   └── products/
│   │       └── productSlice.ts
│   │
│   ├── utils/                  # Utility functions
│   │   ├── index.ts
│   │   ├── formatters.ts
│   │   ├── validators.ts
│   │   └── constants.ts
│   │
│   ├── types/                  # TypeScript type definitions
│   │   ├── index.ts
│   │   ├── api.types.ts
│   │   └── models.types.ts
│   │
│   ├── App.tsx                 # Root component
│   ├── App.css                 # App-level styles
│   ├── main.tsx                # Entry point
│   └── index.css               # Global styles
│
├── docs/                       # Documentation
│   └── api/
│
├── .env.example                # Environment variables template
├── .gitignore                  # Git ignore rules
├── .prettierignore             # Prettier ignore rules
├── .prettierrc                 # Prettier configuration
├── eslint.config.js            # ESLint configuration (flat config)
├── index.html                  # HTML entry point
├── jest.config.js              # Jest configuration
├── jest.setup.js               # Jest setup file
├── jsconfig.json               # JS path mapping (or tsconfig.json)
├── package.json                # Dependencies and scripts
├── postcss.config.js           # PostCSS configuration
├── tailwind.config.js          # Tailwind configuration
├── tsconfig.json               # TypeScript configuration
├── tsconfig.node.json          # TypeScript config for Node scripts
├── vite.config.ts              # Vite configuration
└── README.md                   # Project documentation
```

---

## Configuration Files

### 1. `package.json`

```json
{
  "name": "your-project-name",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "lint": "eslint .",
    "lint-fix": "eslint . --fix",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "format": "prettier --write .",
    "format-check": "prettier --check .",
    "pre-commit": "npm run lint-fix && npm run format"
  },
  "dependencies": {
    "@reduxjs/toolkit": "^2.3.0",
    "axios": "^1.7.7",
    "chart.js": "^4.5.1",
    "lucide-react": "^0.453.0",
    "react": "^18.3.1",
    "react-chartjs-2": "^5.3.1",
    "react-dom": "^18.3.1",
    "react-hot-toast": "^2.4.1",
    "react-redux": "^9.1.2",
    "react-router-dom": "^6.27.0"
  },
  "devDependencies": {
    "@eslint/js": "^9.39.1",
    "@types/node": "^22.0.0",
    "@types/react": "^18.3.10",
    "@types/react-dom": "^18.3.0",
    "@vitejs/plugin-react": "^4.3.2",
    "autoprefixer": "^10.4.20",
    "eslint": "^9.39.1",
    "eslint-config-prettier": "^10.1.8",
    "eslint-plugin-import": "^2.32.0",
    "eslint-plugin-react": "^7.37.5",
    "eslint-plugin-react-hooks": "^5.2.0",
    "eslint-plugin-react-refresh": "^0.4.12",
    "eslint-plugin-simple-import-sort": "^12.1.1",
    "globals": "^15.15.0",
    "jest": "^30.2.0",
    "jest-environment-jsdom": "^30.2.0",
    "postcss": "^8.4.47",
    "prettier": "^3.6.2",
    "tailwindcss": "^3.4.14",
    "typescript": "^5.5.3",
    "vite": "^7.2.4"
  }
}
```

### 2. `vite.config.ts`

```typescript
import path from 'path';
import { fileURLToPath } from 'url';

import react from '@vitejs/plugin-react';
import { defineConfig } from 'vite';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

export default defineConfig({
  plugins: [react()],
  resolve: {
    extensions: ['.ts', '.tsx', '.js', '.jsx', '.json'],
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
      '@assets': path.resolve(__dirname, './src/assets'),
      '@utils': path.resolve(__dirname, './src/utils'),
      '@types': path.resolve(__dirname, './src/types'),
      '@store': path.resolve(__dirname, './src/store'),
      '@hooks': path.resolve(__dirname, './src/hooks'),
      '@services': path.resolve(__dirname, './src/services'),
      '@routes': path.resolve(__dirname, './src/routes'),
    },
  },
  server: {
    port: 3000,
    open: true,
  },
  build: {
    outDir: 'dist',
    sourcemap: true,
  },
});
```

### 3. `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,

    /* Bundler mode */
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "isolatedModules": true,
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",

    /* Linting */
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,

    /* Path Aliases */
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@assets/*": ["src/assets/*"],
      "@utils/*": ["src/utils/*"],
      "@types/*": ["src/types/*"],
      "@store/*": ["src/store/*"],
      "@hooks/*": ["src/hooks/*"],
      "@services/*": ["src/services/*"],
      "@routes/*": ["src/routes/*"]
    }
  },
  "include": ["src"]
}
```

### 4. `tailwind.config.js`

```javascript
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: '#3b82f6',
        secondary: '#1f2937',
        dark: '#111827',
        error: '#dc2626',
        success: '#10b981',
        warning: '#f59e0b',
        info: '#3b82f6',
      },
      fontSize: {
        xs: '0.75rem',
        sm: '0.8125rem',
        base: '0.875rem',
        md: '0.9375rem',
        lg: '1rem',
        xl: '1.125rem',
        '2xl': '1.25rem',
        '3xl': '1.5rem',
        '4xl': '1.875rem',
        '5xl': '2.25rem',
        '6xl': '3rem',
      },
      fontFamily: {
        body: ['Inter', 'sans-serif'],
        heading: ['Inter', 'sans-serif'],
        mono: ['Fira Code', 'monospace'],
      },
      borderRadius: {
        DEFAULT: '4px',
        md: '4px',
        lg: '6px',
      },
      transitionDuration: {
        DEFAULT: '300ms',
      },
    },
  },
  plugins: [],
};
```

### 5. `eslint.config.js`

```javascript
import pluginJs from '@eslint/js';
import pluginImport from 'eslint-plugin-import';
import pluginReact from 'eslint-plugin-react';
import simpleImportSort from 'eslint-plugin-simple-import-sort';
import globals from 'globals';

export default [
  {
    ignores: [
      '**/dist/**',
      '**/build/**',
      '**/node_modules/**',
      '**/*.config.js',
      '**/*.config.ts',
      '**/coverage/**',
      '**/.vite/**',
    ],
  },

  pluginJs.configs.recommended,
  pluginReact.configs.flat.recommended,

  {
    files: ['**/*.{js,mjs,cjs,jsx,ts,tsx}'],
    plugins: {
      import: pluginImport,
      'simple-import-sort': simpleImportSort,
    },
    languageOptions: {
      globals: globals.browser,
    },
    settings: {
      react: {
        version: 'detect',
      },
    },
    rules: {
      semi: ['error', 'always'],
      quotes: ['error', 'single', { avoidEscape: true }],
      indent: ['error', 2, { SwitchCase: 1 }],
      'comma-dangle': ['error', 'always-multiline'],
      'object-curly-spacing': ['error', 'always'],
      'brace-style': ['error', '1tbs', { allowSingleLine: true }],
      'no-trailing-spaces': 'error',
      'eol-last': ['error', 'always'],

      'no-console': 'warn',
      'no-undef': 'error',
      'consistent-return': 'error',
      'prefer-const': 'error',
      'no-var': 'error',
      'object-shorthand': ['error', 'always'],
      'arrow-body-style': ['error', 'as-needed'],
      'no-unused-vars': [
        'error',
        {
          argsIgnorePattern: '^_',
          varsIgnorePattern: '^_',
          caughtErrorsIgnorePattern: '^_',
        },
      ],
      'react/prop-types': 'off',
      'react/react-in-jsx-scope': 'off',

      'simple-import-sort/imports': [
        'error',
        {
          groups: [
            ['^react', '^@?\\w'],
            ['^@/'],
            [
              '^@components',
              '^@assets',
              '^@utils',
              '^@types',
              '^@store',
              '^@hooks',
              '^@services',
            ],
            ['^\\.'],
          ],
        },
      ],
      'simple-import-sort/exports': 'error',
      'import/first': 'error',
      'import/newline-after-import': 'error',
      'import/no-duplicates': 'error',
    },
  },
];
```

### 6. `.prettierrc`

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 80,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

### 7. `postcss.config.js`

```javascript
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};
```

### 8. `jest.config.js`

```javascript
export default {
  collectCoverage: true,
  collectCoverageFrom: ['src/**/*.{ts,tsx,js,jsx}'],
  coverageDirectory: 'coverage',
  testEnvironment: 'jest-environment-jsdom',
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  verbose: true,
  moduleNameMapper: {
    '\\.(jpg|jpeg|png|gif|eot|otf|webp|svg|ttf|woff|woff2|mp4|webm|wav|mp3|m4a|aac|oga)$':
      '<rootDir>/src/__mocks__/fileMock.js',
    '\\.css$': 'identity-obj-proxy',
    '^@/(.*)$': '<rootDir>/src/$1',
    '^@components/(.*)$': '<rootDir>/src/components/$1',
    '^@assets/(.*)$': '<rootDir>/src/assets/$1',
    '^@utils/(.*)$': '<rootDir>/src/utils/$1',
    '^@types/(.*)$': '<rootDir>/src/types/$1',
    '^@store/(.*)$': '<rootDir>/src/store/$1',
    '^@hooks/(.*)$': '<rootDir>/src/hooks/$1',
    '^@services/(.*)$': '<rootDir>/src/services/$1',
  },
  transform: {
    '^.+\\.(ts|tsx|js|jsx)$': 'babel-jest',
  },
  coverageReporters: ['html', 'text', 'lcov'],
};
```

### 9. `jest.setup.js`

```javascript
import { TextDecoder, TextEncoder } from 'util';

import '@testing-library/jest-dom';

global.TextEncoder = TextEncoder;
global.TextDecoder = TextDecoder;
```

### 10. `.gitignore`

  ```
  logs
  *.log
  npm-debug.log*
  yarn-debug.log*
  yarn-error.log*
  pnpm-debug.log*
  lerna-debug.log*

  node_modules
  dist
  dist-ssr
  *.local

  *.tsbuildinfo

  .env
  .env.*.local
  .env.local

  coverage/

  .vite/
  .cache/
  .parcel-cache/

  build/
  out/

  .vscode/settings.json

  ```

### 11. `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />

    <title>Your Application Name</title>
    <meta name="description" content="Your application description for SEO" />
    <meta name="author" content="Your Company Name" />

    <link rel="icon" type="image/x-icon" href="/favicon.ico" />
    <link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png" />
    <link rel="manifest" href="/manifest.json" />
    <meta name="theme-color" content="#3b82f6" />

    <!-- Open Graph for social sharing -->
    <meta property="og:title" content="Your Application Name" />
    <meta property="og:description" content="Your application description" />
    <meta property="og:type" content="website" />
    <meta property="og:url" content="https://yourapp.com/" />
    <meta property="og:image" content="/og-image.png" />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

---

## Architecture Patterns

### Service Layer Pattern

**Purpose:** Centralize all HTTP requests and API logic outside of components/slices.

#### Example: `src/services/api.config.ts`

```typescript
import axios, { AxiosError } from 'axios';

const BASE_URL = import.meta.env.VITE_API_BASE_URL || 'http://localhost:8000';

export const apiClient = axios.create({
  baseURL: BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
  timeout: 10000,
});

export const createAuthHeaders = (accessToken: string) => ({
  Authorization: `Bearer ${accessToken}`,
});

export const handleApiError = (error: unknown) => {
  if (axios.isAxiosError(error)) {
    const axiosError = error as AxiosError<{ message?: string }>;
    if (axiosError.response) {
      return {
        message: axiosError.response.data?.message || 'An error occurred',
        status: axiosError.response.status,
      };
    } else if (axiosError.request) {
      return {
        message: 'No response from server. Please check your connection.',
        status: 0,
      };
    }
  }
  return {
    message:
      error instanceof Error ? error.message : 'An unexpected error occurred',
    status: 500,
  };
};
```

#### Example: `src/services/product.service.ts`

```typescript
import { apiClient, createAuthHeaders, handleApiError } from './api.config';

export interface Product {
  id: string;
  name: string;
  price: number;
  description: string;
  stock: number;
}

export const productService = {
  async getAll(accessToken: string): Promise<Product[]> {
    try {
      const response = await apiClient.get<Product[]>('/products', {
        headers: createAuthHeaders(accessToken),
      });
      return response.data;
    } catch (error) {
      throw handleApiError(error);
    }
  },

  async getById(id: string, accessToken: string): Promise<Product> {
    try {
      const response = await apiClient.get<Product>(`/products/${id}`, {
        headers: createAuthHeaders(accessToken),
      });
      return response.data;
    } catch (error) {
      throw handleApiError(error);
    }
  },

  async create(
    product: Omit<Product, 'id'>,
    accessToken: string,
  ): Promise<Product> {
    try {
      const response = await apiClient.post<Product>('/products', product, {
        headers: createAuthHeaders(accessToken),
      });
      return response.data;
    } catch (error) {
      throw handleApiError(error);
    }
  },

  async update(
    id: string,
    product: Partial<Product>,
    accessToken: string,
  ): Promise<Product> {
    try {
      const response = await apiClient.put<Product>(
        `/products/${id}`,
        product,
        {
          headers: createAuthHeaders(accessToken),
        },
      );
      return response.data;
    } catch (error) {
      throw handleApiError(error);
    }
  },

  async delete(id: string, accessToken: string): Promise<void> {
    try {
      await apiClient.delete(`/products/${id}`, {
        headers: createAuthHeaders(accessToken),
      });
    } catch (error) {
      throw handleApiError(error);
    }
  },
};
```

---

## Component Organization

### Atomic Design Hierarchy

#### 1. **Atoms** (`src/components/atoms/`)

Basic building blocks that cannot be broken down further.

**Example: `Button.tsx`**

```typescript
import React from 'react';

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  isLoading?: boolean;
}

export const Button: React.FC<ButtonProps> = ({
  children,
  variant = 'primary',
  size = 'md',
  isLoading = false,
  disabled,
  className = '',
  ...props
}) => {
  const baseStyles = 'rounded-md font-medium transition-colors focus:outline-none focus:ring-2';

  const variantStyles = {
    primary: 'bg-primary text-white hover:bg-primary/90 focus:ring-primary/50',
    secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300 focus:ring-gray-400',
    danger: 'bg-error text-white hover:bg-error/90 focus:ring-error/50',
  };

  const sizeStyles = {
    sm: 'px-3 py-1.5 text-sm',
    md: 'px-4 py-2 text-base',
    lg: 'px-6 py-3 text-lg',
  };

  return (
    <button
      className={`${baseStyles} ${variantStyles[variant]} ${sizeStyles[size]} ${className}`}
      disabled={disabled || isLoading}
      {...props}
    >
      {isLoading ? 'Loading...' : children}
    </button>
  );
};
```

**Example: `Input.tsx`**

```typescript
import React from 'react';

interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label?: string;
  error?: string;
}

export const Input: React.FC<InputProps> = ({
  label,
  error,
  className = '',
  id,
  ...props
}) => {
  const inputId = id || label?.toLowerCase().replace(/\s+/g, '-');

  return (
    <div className="w-full">
      {label && (
        <label htmlFor={inputId} className="block text-sm font-medium text-gray-700 mb-1">
          {label}
        </label>
      )}
      <input
        id={inputId}
        className={`w-full px-3 py-2 border rounded-md focus:outline-none focus:ring-2 focus:ring-primary ${
          error ? 'border-error' : 'border-gray-300'
        } ${className}`}
        {...props}
      />
      {error && <p className="mt-1 text-sm text-error">{error}</p>}
    </div>
  );
};
```

#### 2. **Molecules** (`src/components/molecules/`)

Simple combinations of atoms.

**Example: `SearchBar.tsx`**

```typescript
import React from 'react';
import { Search } from 'lucide-react';

import { Input } from '@components/atoms/Input';

interface SearchBarProps {
  value: string;
  onChange: (value: string) => void;
  placeholder?: string;
}

export const SearchBar: React.FC<SearchBarProps> = ({
  value,
  onChange,
  placeholder = 'Search...',
}) => (
  <div className="relative">
    <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400 w-5 h-5" />
    <Input
      type="text"
      value={value}
      onChange={(e) => onChange(e.target.value)}
      placeholder={placeholder}
      className="pl-10"
    />
  </div>
);
```

#### 3. **Compounds** (`src/components/compounds/`)

Complex, reusable components that combine molecules and atoms.

**Example: `Header/index.tsx`**

```typescript
import React from 'react';
import { Menu, Bell, User } from 'lucide-react';

import { Button } from '@components/atoms/Button';

interface HeaderProps {
  onMenuClick: () => void;
  userName?: string;
}

export const Header: React.FC<HeaderProps> = ({ onMenuClick, userName }) => (
  <header className="bg-white border-b border-gray-200 px-6 py-4 flex items-center justify-between">
    <div className="flex items-center gap-4">
      <Button
        variant="secondary"
        size="sm"
        onClick={onMenuClick}
        className="lg:hidden"
      >
        <Menu className="w-5 h-5" />
      </Button>
      <h1 className="text-xl font-bold text-gray-900">Dashboard</h1>
    </div>

    <div className="flex items-center gap-4">
      <button className="relative p-2 text-gray-600 hover:text-gray-900">
        <Bell className="w-5 h-5" />
        <span className="absolute top-1 right-1 w-2 h-2 bg-error rounded-full" />
      </button>
      <div className="flex items-center gap-2">
        <User className="w-5 h-5 text-gray-600" />
        <span className="text-sm font-medium">{userName || 'Guest'}</span>
      </div>
    </div>
  </header>
);
```

#### 4. **Pages** (`src/components/pages/`)

Full page components that use compounds, molecules, and atoms.

**Example: `ProductsPage/index.tsx`**

```typescript
import React, { useEffect, useState } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import toast from 'react-hot-toast';

import { Button } from '@components/atoms/Button';
import { Spinner } from '@components/atoms/Spinner';
import { Header } from '@components/compounds/Header';
import { fetchProducts } from '@store/products/productSlice';
import { RootState, AppDispatch } from '@store/redux';

import { ProductTable } from './components/ProductTable';
import { ProductModal } from './components/ProductModal';

export const ProductsPage: React.FC = () => {
  const dispatch = useDispatch<AppDispatch>();
  const { data: products, loading, error } = useSelector((state: RootState) => state.products);
  const { tokens } = useSelector((state: RootState) => state.auth);

  const [isModalOpen, setIsModalOpen] = useState(false);
  const [searchTerm, setSearchTerm] = useState('');

  useEffect(() => {
    if (tokens?.access) {
      dispatch(fetchProducts(tokens.access));
    }
  }, [dispatch, tokens]);

  useEffect(() => {
    if (error) {
      toast.error(error);
    }
  }, [error]);

  const filteredProducts = products.filter((product) =>
    product.name.toLowerCase().includes(searchTerm.toLowerCase())
  );

  if (loading) {
    return (
      <div className="flex items-center justify-center h-screen">
        <Spinner />
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-gray-50">
      <Header onMenuClick={() => {}} userName="John Doe" />

      <main className="container mx-auto px-6 py-8">
        <div className="flex justify-between items-center mb-6">
          <h2 className="text-2xl font-bold text-gray-900">Products</h2>
          <Button onClick={() => setIsModalOpen(true)}>Add Product</Button>
        </div>

        <ProductTable
          products={filteredProducts}
          onSearch={setSearchTerm}
          searchTerm={searchTerm}
        />
      </main>

      <ProductModal
        isOpen={isModalOpen}
        onClose={() => setIsModalOpen(false)}
      />
    </div>
  );
};
```

---

## State Management

### Redux Store Configuration

**`src/store/redux.ts`**

```typescript
import { configureStore } from '@reduxjs/toolkit';

import authReducer from './auth/authSlice';
import productsReducer from './products/productSlice';

export const store = configureStore({
  reducer: {
    auth: authReducer,
    products: productsReducer,
  },
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

### Feature Slice Pattern with Caching

**`src/store/products/productSlice.ts`**

```typescript
import { createSlice, createAsyncThunk, PayloadAction } from '@reduxjs/toolkit';

import { productService, Product } from '@services/product.service';

interface ProductState {
  data: Product[];
  loading: boolean;
  error: string | null;
  lastFetched: number | null;
}

const initialState: ProductState = {
  data: [],
  loading: false,
  error: null,
  lastFetched: null,
};

const CACHE_DURATION = 5 * 60 * 1000; // 5 minutes

export const fetchProducts = createAsyncThunk(
  'products/fetchProducts',
  async (accessToken: string, { getState }) => {
    const state = getState() as { products: ProductState };
    const now = Date.now();

    if (
      state.products.lastFetched &&
      now - state.products.lastFetched < CACHE_DURATION
    ) {
      return { fromCache: true, data: state.products.data };
    }

    const data = await productService.getAll(accessToken);
    return { fromCache: false, data };
  },
);

export const createProduct = createAsyncThunk(
  'products/createProduct',
  async ({
    product,
    accessToken,
  }: {
    product: Omit<Product, 'id'>;
    accessToken: string;
  }) => {
    const data = await productService.create(product, accessToken);
    return data;
  },
);

export const updateProduct = createAsyncThunk(
  'products/updateProduct',
  async ({
    id,
    product,
    accessToken,
  }: {
    id: string;
    product: Partial<Product>;
    accessToken: string;
  }) => {
    const data = await productService.update(id, product, accessToken);
    return data;
  },
);

export const deleteProduct = createAsyncThunk(
  'products/deleteProduct',
  async ({ id, accessToken }: { id: string; accessToken: string }) => {
    await productService.delete(id, accessToken);
    return id;
  },
);

const productSlice = createSlice({
  name: 'products',
  initialState,
  reducers: {
    clearProducts: (state) => {
      state.data = [];
      state.lastFetched = null;
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchProducts.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(fetchProducts.fulfilled, (state, action) => {
        state.loading = false;
        if (!action.payload.fromCache) {
          state.data = action.payload.data;
          state.lastFetched = Date.now();
        }
      })
      .addCase(fetchProducts.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message || 'Failed to fetch products';
      })
      .addCase(createProduct.fulfilled, (state, action) => {
        state.data.push(action.payload);
      })
      .addCase(updateProduct.fulfilled, (state, action) => {
        const index = state.data.findIndex((p) => p.id === action.payload.id);
        if (index !== -1) {
          state.data[index] = action.payload;
        }
      })
      .addCase(deleteProduct.fulfilled, (state, action) => {
        state.data = state.data.filter((p) => p.id !== action.payload);
      });
  },
});

export const { clearProducts } = productSlice.actions;
export default productSlice.reducer;
```

---

## Service Layer

All API calls should be abstracted into service files. **Never make axios calls directly from components or Redux slices.**

### Service Structure Template

```typescript
// src/services/[feature].service.ts
import { apiClient, createAuthHeaders, handleApiError } from './api.config';

export interface EntityType {
  id: string;
  // ... other fields
}

export const entityService = {
  async getAll(accessToken: string): Promise<EntityType[]> {
    try {
      const response = await apiClient.get<EntityType[]>('/entities', {
        headers: createAuthHeaders(accessToken),
      });
      return response.data;
    } catch (error) {
      throw handleApiError(error);
    }
  },

  async getById(id: string, accessToken: string): Promise<EntityType> {
    try {
      const response = await apiClient.get<EntityType>(`/entities/${id}`, {
        headers: createAuthHeaders(accessToken),
      });
      return response.data;
    } catch (error) {
      throw handleApiError(error);
    }
  },

  async create(
    entity: Omit<EntityType, 'id'>,
    accessToken: string,
  ): Promise<EntityType> {
    try {
      const response = await apiClient.post<EntityType>('/entities', entity, {
        headers: createAuthHeaders(accessToken),
      });
      return response.data;
    } catch (error) {
      throw handleApiError(error);
    }
  },

  async update(
    id: string,
    entity: Partial<EntityType>,
    accessToken: string,
  ): Promise<EntityType> {
    try {
      const response = await apiClient.put<EntityType>(
        `/entities/${id}`,
        entity,
        {
          headers: createAuthHeaders(accessToken),
        },
      );
      return response.data;
    } catch (error) {
      throw handleApiError(error);
    }
  },

  async delete(id: string, accessToken: string): Promise<void> {
    try {
      await apiClient.delete(`/entities/${id}`, {
        headers: createAuthHeaders(accessToken),
      });
    } catch (error) {
      throw handleApiError(error);
    }
  },
};
```

---

## Routing

### Route Configuration

**`src/routes/routes.config.ts`**

```typescript
export const ROUTES = {
  HOME: '/',
  LOGIN: '/login',
  DASHBOARD: '/dashboard',
  PRODUCTS: '/products',
  PRODUCT_DETAIL: '/products/:id',
  SETTINGS: '/settings',
  NOT_FOUND: '*',
};
```

**`src/routes/ProtectedRoute.tsx`**

```typescript
import React from 'react';
import { Navigate } from 'react-router-dom';
import { useSelector } from 'react-redux';

import { RootState } from '@store/redux';

import { ROUTES } from './routes.config';

interface ProtectedRouteProps {
  children: React.ReactNode;
}

export const ProtectedRoute: React.FC<ProtectedRouteProps> = ({ children }) => {
  const { tokens } = useSelector((state: RootState) => state.auth);

  if (!tokens?.access) {
    return <Navigate to={ROUTES.LOGIN} replace />;
  }

  return <>{children}</>;
};
```

**`src/routes/AppRoutes.tsx`**

```typescript
import React from 'react';
import { Routes, Route } from 'react-router-dom';

import { Layout } from '@components/compounds/Layout';
import {
  HomePage,
  LoginPage,
  DashboardPage,
  ProductsPage,
  ErrorPage,
} from '@components/pages';

import { ProtectedRoute } from './ProtectedRoute';
import { ROUTES } from './routes.config';

export const AppRoutes: React.FC = () => (
  <Routes>
    <Route path={ROUTES.LOGIN} element={<LoginPage />} />

    <Route element={<Layout />}>
      <Route path={ROUTES.HOME} element={<HomePage />} />

      <Route
        path={ROUTES.DASHBOARD}
        element={
          <ProtectedRoute>
            <DashboardPage />
          </ProtectedRoute>
        }
      />

      <Route
        path={ROUTES.PRODUCTS}
        element={
          <ProtectedRoute>
            <ProductsPage />
          </ProtectedRoute>
        }
      />
    </Route>

    <Route path={ROUTES.NOT_FOUND} element={<ErrorPage />} />
  </Routes>
);
```

---

## Styling Guidelines

### Tailwind CSS Patterns

#### Common Input Style

```typescript
const inputClassName = `
  py-2 pr-4 pl-10 text-sm rounded-md border border-gray-200
  focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent
  w-full bg-white text-gray-900
`;
```

#### Action Button Pattern

```typescript
<button
  onClick={(e) => {
    e.stopPropagation();
    handleAction();
  }}
  className="p-2 text-gray-400 hover:text-primary hover:bg-primary/5 rounded-md transition-colors"
>
  <Icon className="w-4 h-4" />
</button>
```

#### Card Pattern

```typescript
<div className="bg-white rounded-lg shadow-sm border border-gray-200 p-6">
  {/* Card content */}
</div>
```

---

## Testing Setup

### Unit Test Example

**`src/components/atoms/__tests__/Button.test.tsx`**

```typescript
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import '@testing-library/jest-dom';

import { Button } from '../Button';

describe('Button', () => {
  it('renders with correct text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  it('calls onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  it('is disabled when isLoading is true', () => {
    render(<Button isLoading>Click me</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });

  it('applies correct variant styles', () => {
    render(<Button variant="danger">Delete</Button>);
    const button = screen.getByRole('button');
    expect(button).toHaveClass('bg-error');
  });
});
```

---

## Development Workflow

### Git Workflow

1. **Branch naming:**
   - `feat/feature-name` - New features
   - `fix/bug-description` - Bug fixes
   - `refactor/description` - Code refactoring
   - `docs/description` - Documentation updates

2. **Commit messages (Conventional Commits):**
   ```
   feat(products): add product filtering functionality
   fix(auth): resolve token refresh issue
   refactor(components): extract reusable modal component
   docs(readme): update installation instructions
   ```

### Pre-commit Workflow

```bash
npm run pre-commit
```

This runs:

1. `npm run lint-fix` - Auto-fix linting issues
2. `npm run format` - Format code with Prettier

---

## Best Practices

### 1. **Component Design**

- Keep components small and focused (single responsibility)
- Use TypeScript interfaces for props
- Export components from `index.ts` files for clean imports
- Prefer function components with hooks over class components

### 2. **State Management**

- Use Redux for global state (auth, shared data)
- Use local state (`useState`) for UI-only state
- Implement caching in Redux slices for API data (5-minute pattern)
- Always handle loading and error states

### 3. **API Calls**

- Never call axios directly from components
- Always use service layer functions
- Handle errors consistently with `handleApiError`
- Include auth headers using `createAuthHeaders`

### 4. **Styling**

- Use Tailwind utility classes
- Create reusable component styles as constants
- Follow the existing input/button patterns
- Use `className` prop for component customization

### 5. **Performance**

- Implement caching for frequently fetched data
- Use `React.memo` for expensive components
- Lazy load routes with `React.lazy`
- Optimize images and assets

### 6. **Code Quality**

- Run linter before committing: `npm run lint-fix`
- Write unit tests for critical components
- Use TypeScript strictly (no `any` types)
- Follow import order rules (enforced by ESLint)

### 7. **Security**

- Store sensitive data in environment variables
- Never commit `.env` files
- Validate user inputs
- Sanitize data before rendering

---

## Scripts & Commands

```bash
# Development
npm run dev              # Start dev server (localhost:3000)
npm run build            # Build for production
npm run preview          # Preview production build

# Testing
npm run test             # Run tests once
npm run test:watch       # Run tests in watch mode
npm run test:coverage    # Generate coverage report

# Code Quality
npm run lint             # Check for linting errors
npm run lint-fix         # Auto-fix linting errors
npm run format           # Format code with Prettier
npm run format-check     # Check if code is formatted

# Pre-commit
npm run pre-commit       # Run lint-fix + format (before committing)
```

---

## Environment Variables

Create a `.env` file in the root:

```env
# API Configuration
VITE_API_BASE_URL=http://localhost:8000/api
VITE_API_TIMEOUT=10000

# Feature Flags
VITE_ENABLE_ANALYTICS=false
VITE_ENABLE_DEBUG_MODE=true

# Environment
VITE_ENV=development
```

Create a `.env.example` (commit this):

```env
# API Configuration
VITE_API_BASE_URL=
VITE_API_TIMEOUT=

# Feature Flags
VITE_ENABLE_ANALYTICS=
VITE_ENABLE_DEBUG_MODE=

# Environment
VITE_ENV=
```

---

## Migration from JavaScript

To migrate this structure to TypeScript:

1. Rename all `.jsx` → `.tsx` and `.js` → `.ts`
2. Add `tsconfig.json` and `tsconfig.node.json`
3. Install type definitions:
   ```bash
   npm install -D @types/node @types/react @types/react-dom
   ```
4. Add interfaces for all props, state, and API responses
5. Replace `jsconfig.json` path mappings with `tsconfig.json`
6. Update `vite.config.js` → `vite.config.ts`
7. Update jest config to handle TypeScript files

---

## Maintenance & Updates

### Regular Tasks

- **Weekly:** Review and update dependencies (`npm outdated`)
- **Monthly:** Run security audit (`npm audit`)
- **Quarterly:** Review and refactor technical debt
- **Annually:** Evaluate major version upgrades (React, Vite, etc.)

### Dependency Updates

```bash
# Check outdated packages
npm outdated

# Update specific package
npm install package-name@latest

# Update all minor and patch versions
npm update

# Interactive update tool (optional)
npx npm-check-updates -u
npm install
```

---

## Troubleshooting

### Common Issues

**Issue:** Import aliases not working

- **Solution:** Check `tsconfig.json` paths match `vite.config.ts` aliases

**Issue:** ESLint errors on save

- **Solution:** Ensure VS Code ESLint extension is installed and enabled

**Issue:** Tailwind styles not applying

- **Solution:** Check `tailwind.config.js` content paths include all file extensions

**Issue:** Jest can't resolve path aliases

- **Solution:** Update `moduleNameMapper` in `jest.config.js` to match tsconfig paths

---

## Resources

- [React Documentation](https://react.dev)
- [Vite Documentation](https://vitejs.dev)
- [Redux Toolkit Documentation](https://redux-toolkit.js.org)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [React Router Documentation](https://reactrouter.com)

---

## Support & Contribution

For questions or suggestions about this guide, please contact the development team or open an issue in the project repository.

**Last Updated:** December 2025  
**Maintained By:** Engineering Team
