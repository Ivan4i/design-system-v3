# Design System Documentation

## 📋 Содержание

1. [Основы](#основы)
2. [Цветовая палитра](#цветовая-палитра)
3. [Типографика](#типографика)
4. [Spacing & Layout](#spacing--layout)
5. [Компоненты](#компоненты)
6. [Паттерны](#паттерны)
7. [Состояния](#состояния)
8. [Иконки](#иконки)

---

## Основы

### Принципы дизайна

- **Консистентность**: Единообразие цветов, типографики и компонентов во всех продуктах
- **Читаемость**: Четкая визуальная иерархия с использованием оттенков серого и акцентных цветов
- **Эффективность**: Минималистичный и функциональный подход к дизайну интерфейсов
- **Адаптивность**: Гибкая система, которая работает на всех устройствах и платформах

### Философия

> Простота и ясность превыше всего. Каждый элемент должен иметь четкую цель и работать в гармонии с остальной системой.

---

## Цветовая палитра

### Primary Colors

```css
/* Основной цвет бренда - Blue */
--color-primary: #3384C6;         /* Blue-00 */
--color-primary-hover: #2B6FA8;   /* Darker Blue */
--color-primary-active: #235A8A;  /* Even Darker Blue */
--color-primary-light: #43ABFF;   /* Blue-10 */
--color-primary-dark: #3384C6;    /* Blue-00 */

/* Вторичный цвет - Light Blue */
--color-secondary: #43ABFF;       /* Blue-10 */
--color-secondary-hover: #3699E6; /* Darker */
--color-secondary-active: #2B87CC; /* Even Darker */
--color-secondary-light: #B9E0FF; /* Blue-20 */
--color-secondary-subtle: #E8F5FF; /* Blue-Subtle */
```

### Semantic Colors

```css
/* Success / Trend Up */
--color-success: #00C853;
--color-success-bg: #E8F5E9;
--color-success-border: #81C784;

/* Error / Trend Down */
--color-error: #FF434E;           /* Red */
--color-error-bg: #FFF4F4;        /* Red-Subtle-2 */
--color-error-border: #FFACB1;    /* Red-Light */
--color-error-light: #FFE1E3;     /* Red-Subtle */

/* Warning / Hot */
--color-warning: #FFC107;
--color-warning-bg: #FFF9E6;
--color-warning-border: #FFD54F;

/* Info */
--color-info: #43ABFF;            /* Blue-10 */
--color-info-bg: #E8F5FF;         /* Blue-Subtle */
--color-info-border: #B9E0FF;     /* Blue-20 */
```

### Neutral Colors

```css
/* Text */
--color-text-primary: #000E19;    /* Black */
--color-text-secondary: #333E47;  /* Gray-30 */
--color-text-tertiary: #757D83;   /* Gray-20 */
--color-text-disabled: #B3B7BA;   /* Gray-10 */
--color-text-inverse: #FFFFFF;    /* White */

/* Backgrounds */
--color-bg-primary: #FFFFFF;      /* White */
--color-bg-secondary: #F7F8F8;    /* Gray-BG Subtle */
--color-bg-tertiary: #F2F3F4;     /* Gray-BG */
--color-bg-elevated: #FFFFFF;     /* White */
--color-bg-overlay: rgba(0, 14, 25, 0.5); /* Black with opacity */
--color-bg-card: #F0F4F8;         /* Slate-50 */

/* Stroke / Borders */
--color-border-primary: #DBDDDF;  /* Gray-Line */
--color-border-secondary: #F2F3F4; /* Gray-BG */
--color-border-focus: #43ABFF;    /* Blue-10 */
--color-border-disabled: #B3B7BA; /* Gray-10 */

/* Shades */
--color-gray-50: #F7F8F8;         /* Gray-BG Subtle */
--color-gray-100: #F2F3F4;        /* Gray-BG */
--color-gray-200: #DBDDDF;        /* Gray-Line */
--color-gray-300: #B3B7BA;        /* Gray-10 */
--color-gray-400: #B3B7BA;        /* Gray-10 */
--color-gray-500: #757D83;        /* Gray-20 */
--color-gray-600: #757D83;        /* Gray-20 */
--color-gray-700: #333E47;        /* Gray-30 */
--color-gray-800: #262626;        /* Zinc-800 */
--color-gray-900: #000E19;        /* Black */
--color-black: #000E19;           /* Black */
--color-white: #FFFFFF;           /* White */
```

### Chart Colors

```css
/* Для графиков и визуализации данных */
--color-chart-1: #3384C6;         /* Blue-00 */
--color-chart-2: #43ABFF;         /* Blue-10 */
--color-chart-3: #00C853;         /* Green */
--color-chart-4: #FF434E;         /* Red */
--color-chart-5: #FFC107;         /* Yellow/Warning */
--color-chart-6: #9C27B0;         /* Purple */
--color-chart-7: #FF9800;         /* Orange */
--color-chart-8: #00BCD4;         /* Cyan */
```

### Gradients

```css
/* Градиенты для специальных элементов */
--gradient-primary: linear-gradient(135deg, #3384C6 0%, #43ABFF 100%);
--gradient-secondary: linear-gradient(135deg, #B9E0FF 0%, #E8F5FF 100%);
--gradient-accent: linear-gradient(135deg, #43ABFF 0%, #B9E0FF 100%);
--gradient-overlay: linear-gradient(180deg, rgba(0, 14, 25, 0) 0%, rgba(0, 14, 25, 0.6) 100%);
```

### Brand Icon Colors

```css
/* Цвета для иконок брендов и социальных сетей */
--color-brand-facebook: #1877F2;
--color-brand-twitter: #1DA1F2;
--color-brand-instagram: #E4405F;
--color-brand-linkedin: #0A66C2;
--color-brand-youtube: #FF0000;
--color-brand-github: #181717;
```

---

## Типографика

### Font Family

```css
--font-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
--font-secondary: 'Urbanist', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', 'Courier New', monospace;
```

### Font Sizes

```css
--font-size-xs: 0.75rem;    /* 12px */
--font-size-sm: 0.875rem;   /* 14px */
--font-size-base: 1rem;     /* 16px */
--font-size-md: 1.125rem;   /* 18px */
--font-size-lg: 1.25rem;    /* 20px */
--font-size-xl: 1.5rem;     /* 24px */
--font-size-2xl: 2rem;      /* 32px */
--font-size-3xl: 2.5rem;    /* 40px */
--font-size-4xl: 3rem;      /* 48px */
--font-size-5xl: 3.75rem;   /* 60px */
--font-size-6xl: 3.85rem;   /* 61.6px - based on leading-[61.60px] */
```

### Font Weights

```css
--font-weight-thin: 100;
--font-weight-light: 300;
--font-weight-normal: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--font-weight-extrabold: 800;
--font-weight-black: 900;
```

### Line Heights

```css
--line-height-tight: 1.25;      /* 125% */
--line-height-snug: 1.375;      /* 137.5% */
--line-height-normal: 1.5;      /* 150% */
--line-height-relaxed: 1.625;   /* 162.5% */
--line-height-loose: 2;         /* 200% */
```

### Text Styles

#### Headings

- **H1**: Font: Urbanist, Size: 60px (3.75rem), Weight: 500 (Medium), Line Height: 61.6px, Color: #000E19
- **H2**: Font: Urbanist, Size: 48px (3rem), Weight: 500 (Medium), Line Height: 1.2, Color: #000E19
- **H3**: Font: Urbanist, Size: 40px (2.5rem), Weight: 500 (Medium), Line Height: 1.2, Color: #000E19
- **H4**: Font: Urbanist, Size: 32px (2rem), Weight: 500 (Medium), Line Height: 1.3, Color: #000E19
- **H5**: Font: Urbanist, Size: 24px (1.5rem), Weight: 500 (Medium), Line Height: 1.4, Color: #000E19
- **H6**: Font: Urbanist, Size: 20px (1.25rem), Weight: 500 (Medium), Line Height: 1.4, Color: #000E19

#### Body Text

- **Body Large**: Font: Inter, Size: 18px (1.125rem), Weight: 400 (Normal), Line Height: 1.5, Color: #000E19
- **Body**: Font: Inter, Size: 16px (1rem), Weight: 400 (Normal), Line Height: 1 (16px), Color: #000E19
- **Body Small**: Font: Inter, Size: 14px (0.875rem), Weight: 400 (Normal), Line Height: 1.4, Color: #757D83
- **Caption**: Font: Inter, Size: 12px (0.75rem), Weight: 400 (Normal), Line Height: 0.75 (12px), Color: #757D83

#### Tracking (Letter Spacing)

```css
--letter-spacing-tight: -0.02em;   /* -2% */
--letter-spacing-normal: 0;        /* 0 */
--letter-spacing-wide: 0.02em;     /* 2% */
--letter-spacing-wider: 0.05em;    /* 5% */
```

---

## Spacing & Layout

### Spacing Scale

```css
--space-0: 0;           /* 0px */
--space-1: 0.25rem;     /* 4px */
--space-2: 0.5rem;      /* 8px */
--space-2-5: 0.625rem;  /* 10px - gap-2.5 */
--space-3: 0.75rem;     /* 12px */
--space-4: 1rem;        /* 16px */
--space-5: 1.25rem;     /* 20px */
--space-6: 1.5rem;      /* 24px */
--space-7: 1.75rem;     /* 28px - gap-7 */
--space-8: 2rem;        /* 32px */
--space-10: 2.5rem;     /* 40px */
--space-12: 3rem;       /* 48px - p-12, pt-12, pb-16=64px */
--space-14: 3.5rem;     /* 56px - gap-14 */
--space-16: 4rem;       /* 64px - p-16 */
--space-20: 5rem;       /* 80px */
--space-24: 6rem;       /* 96px */
--space-52: 13rem;      /* 208px - gap-52 */
```

### Border Radius

```css
--radius-none: 0;
--radius-sm: 0.25rem;   /* 4px */
--radius-base: 0.5rem;  /* 8px */
--radius-md: 0.625rem;  /* 10px */
--radius-lg: 0.75rem;   /* 12px - rounded-lg */
--radius-xl: 1rem;      /* 16px - rounded-xl */
--radius-2xl: 1.5rem;   /* 24px - rounded-2xl */
--radius-3xl: 3.75rem;  /* 60px - rounded-tl-[60px] */
--radius-full: 9999px;
```

### Shadows

#### Card Shadows

```css
--shadow-xs: 0 1px 2px 0 rgba(0, 14, 25, 0.05);
--shadow-sm: 0 1px 3px 0 rgba(0, 14, 25, 0.1), 0 1px 2px -1px rgba(0, 14, 25, 0.1);
--shadow-base: 0 4px 6px -1px rgba(0, 14, 25, 0.1), 0 2px 4px -2px rgba(0, 14, 25, 0.1);
--shadow-md: 0 10px 15px -3px rgba(0, 14, 25, 0.1), 0 4px 6px -4px rgba(0, 14, 25, 0.1);
--shadow-lg: 0 20px 25px -5px rgba(0, 14, 25, 0.1), 0 8px 10px -6px rgba(0, 14, 25, 0.1);
--shadow-xl: 0 25px 50px -12px rgba(0, 14, 25, 0.25);
```

#### Button Shadows

```css
--shadow-button: 0 2px 4px 0 rgba(0, 14, 25, 0.1);
--shadow-button-hover: 0 4px 8px 0 rgba(0, 14, 25, 0.15);
--shadow-button-active: 0 1px 2px 0 rgba(0, 14, 25, 0.1);
```

#### Hover Shadows

```css
--shadow-hover-sm: 0 4px 8px 0 rgba(0, 14, 25, 0.12);
--shadow-hover-md: 0 8px 16px 0 rgba(0, 14, 25, 0.15);
--shadow-hover-lg: 0 12px 24px 0 rgba(0, 14, 25, 0.18);
```

### Borders

#### Border Width

```css
--border-width-0: 0;
--border-width-1: 1px;
--border-width-2: 2px;
--border-width-4: 4px;
```

#### Border Offset

```css
--border-offset-0: 0;
--border-offset-1: 1px;
--border-offset-2: 2px;
```

### Opacity Scale

```css
--opacity-0: 0;         /* 0% */
--opacity-5: 0.05;      /* 5% */
--opacity-10: 0.1;      /* 10% */
--opacity-20: 0.2;      /* 20% */
--opacity-30: 0.3;      /* 30% */
--opacity-40: 0.4;      /* 40% */
--opacity-50: 0.5;      /* 50% */
--opacity-60: 0.6;      /* 60% */
--opacity-70: 0.7;      /* 70% */
--opacity-80: 0.8;      /* 80% */
--opacity-90: 0.9;      /* 90% */
--opacity-100: 1;       /* 100% */
```

---

## Компоненты

### 1. Cards

#### Basic Card

- **Padding**: 64px (4rem / p-16)
- **Border Radius**: 12px (0.75rem / rounded-xl)
- **Background**: #F0F4F8 (Slate-50)
- **Shadow**: var(--shadow-base)
- **Border**: None

**Варианты:**
- **Card with Header**: Border radius top: 60px (3.75rem), Background: #F7F8F8 (neutral-50)
- **Elevated Card**: Shadow: var(--shadow-lg), Background: #FFFFFF
- **Outlined Card**: Border: 1px solid #DBDDDF (gray-line)

#### Пример использования

```css
.card {
  padding: 4rem;
  background-color: #F0F4F8;
  border-radius: 0.75rem;
  box-shadow: var(--shadow-base);
}

.card-header {
  padding: 3rem 3rem 4rem;
  background-color: #F7F8F8;
  border-radius: 3.75rem 3.75rem 0 0;
}
```

---

### 2. Buttons

#### Primary Button

- **Size**:
  - Small: Height 32px, Padding 12px 16px, Font 14px
  - Medium: Height 40px, Padding 12px 24px, Font 16px
  - Large: Height 48px, Padding 14px 32px, Font 18px
- **Radius**: 8px (0.5rem / rounded-base)
- **States**:
  - Default: Background #3384C6 (Blue-00), Color #FFFFFF, Shadow var(--shadow-button)
  - Hover: Background #2B6FA8 (Darker), Shadow var(--shadow-button-hover)
  - Active: Background #235A8A (Even Darker), Shadow var(--shadow-button-active)
  - Disabled: Background #B3B7BA (Gray-10), Color #757D83, Opacity 0.5

#### Secondary Button

- **Size**: Same as Primary
- **Radius**: 8px (0.5rem)
- **States**:
  - Default: Background #F2F3F4 (Gray-BG), Color #333E47 (Gray-30), Border none
  - Hover: Background #DBDDDF (Gray-Line), Color #000E19 (Black)

#### Outline Button

- **Border**: 1px solid #DBDDDF (Gray-Line)
- **Background**: Transparent
- **States**:
  - Hover: Background #F7F8F8 (Gray-BG Subtle), Border #B3B7BA (Gray-10)

#### Ghost Button

- **Background**: Transparent
- **States**:
  - Hover: Background rgba(51, 62, 71, 0.05)

---

### 3. Inputs

#### Text Input

- **Height**:
  - Small: 32px
  - Medium: 40px
  - Large: 48px
- **Padding**: 12px 16px
- **Radius**: 8px (0.5rem / rounded-base)
- **Border**: 1px solid #DBDDDF (Gray-Line)
- **States**:
  - Focus: Border #43ABFF (Blue-10), Shadow 0 0 0 3px rgba(67, 171, 255, 0.1)
  - Error: Border #FF434E (Red), Background #FFF4F4 (Red-Subtle-2)
  - Disabled: Background #F2F3F4 (Gray-BG), Color #B3B7BA (Gray-10), Opacity 0.6

#### Textarea

- **Min Height**: 96px
- **Padding**: 12px 16px
- **Radius**: 8px (0.5rem)
- **Resize**: Vertical only

#### Select

- **Height**: 40px (Medium)
- **Padding**: 12px 16px, Padding-right: 40px
- **Icon**: Chevron Down (16px), Position: Right 12px

---

### 4. Badges & Tags

#### Badge

- **Padding**: 4px 12px
- **Radius**: 12px (0.75rem / rounded-lg)
- **Font Size**: 12px (0.75rem)
- **Variants**:
  - Success: Background #E8F5E9, Color #00C853, Border #81C784
  - Error: Background #FFF4F4, Color #FF434E, Border #FFACB1
  - Warning: Background #FFF9E6, Color #FFC107, Border #FFD54F
  - Info: Background #E8F5FF, Color #3384C6, Border #B9E0FF
  - Neutral: Background #F2F3F4, Color #333E47, Border #DBDDDF

#### Tag

- **Padding**: 6px 12px
- **Radius**: 8px (0.5rem / rounded-base)
- **Font Size**: 14px (0.875rem)
- **Close Button**: Size 16px, Color #757D83, Hover #333E47

---

### 5. Forms

#### Form Layout

- **Label**:
  - Margin Bottom: 8px (0.5rem)
  - Font Weight: 500 (Medium)
  - Font Size: 14px (0.875rem)
- **Field Group**:
  - Margin Bottom: 24px (1.5rem)
- **Helper Text**:
  - Margin Top: 6px (0.375rem)
  - Font Size: 12px (0.75rem)
  - Color: #757D83 (Gray-20)
- **Error Message**:
  - Color: #FF434E (Red)
  - Font Size: 12px (0.75rem)

---

### 6. Tables

#### Table Structure

- **Row Height**:
  - Compact: 40px
  - Default: 48px
  - Comfortable: 56px
- **Cell Padding**: 12px 16px
- **Header**:
  - Background: #F7F8F8 (Gray-BG Subtle)
  - Font Weight: 600 (Semibold)
  - Border Bottom: 2px solid #DBDDDF (Gray-Line)
- **Row Borders**: 1px solid #F2F3F4 (Gray-BG)
- **Hover State**: Background #F7F8F8 (Gray-BG Subtle)
- **Striped Rows**: Odd rows #FFFFFF, Even rows #F7F8F8

---

### 7. Navigation

#### Main Navigation

- **Height**: 64px
- **Background**: #FFFFFF
- **Shadow**: var(--shadow-sm)
- **Item Padding**: 12px 24px
- **States**:
  - Default: Color #333E47 (Gray-30)
  - Hover: Background #F7F8F8 (Gray-BG Subtle), Color #000E19 (Black)
  - Active: Color #3384C6 (Blue-00), Border-bottom 2px solid #3384C6

#### Sidebar Navigation

- **Width**: 240px (Desktop), 280px (Expanded)
- **Item Height**: 40px
- **Item Padding**: 12px 16px
- **States**:
  - Default: Color #333E47 (Gray-30)
  - Hover: Background #F7F8F8 (Gray-BG Subtle)
  - Active: Background #E8F5FF (Blue-Subtle), Color #3384C6 (Blue-00), Border-left 3px solid #3384C6

---

### 8. Charts

#### Line Chart

- **Line Width**: 2px
- **Point Radius**: 4px
- **Grid Lines**: Color #F2F3F4 (Gray-BG), Width 1px
- **Colors**: Use var(--color-chart-1) through var(--color-chart-8)

#### Bar Chart

- **Bar Spacing**: 8px
- **Border Radius**: 4px (top only)
- **Colors**: Use var(--color-chart-1) through var(--color-chart-8)

#### Pie/Donut Chart

- **Border Width**: 0px
- **Spacing**: 2px between segments
- **Colors**: Use var(--color-chart-1) through var(--color-chart-8)

---

### 9. Avatars

#### Sizes

- **XS**: 24px
- **Small**: 32px
- **Medium**: 40px
- **Large**: 48px
- **XL**: 64px
- **2XL**: 96px

#### Styles

- **Border Radius**: 50% (rounded-full) or 8px (rounded-base for square)
- **Border**: 2px solid #FFFFFF (optional)
- **Placeholder**: Background #F2F3F4, Color #757D83, Font Weight 500
- **Status Indicator**: Size 8px (for Small), 10px (for Medium+), Border 2px solid #FFFFFF, Colors: Success #00C853, Offline #757D83, Busy #FF434E

---

### 10. List Items

#### List Item

- **Height**: Min 48px (auto with padding)
- **Padding**: 12px 16px
- **Border Bottom**: 1px solid #F2F3F4 (Gray-BG)
- **States**:
  - Hover: Background #F7F8F8 (Gray-BG Subtle)
  - Active: Background #E8F5FF (Blue-Subtle)
  - Selected: Background #E8F5FF (Blue-Subtle), Border-left 3px solid #3384C6 (Blue-00)

---

### 11. Messages / Notifications

#### Toast Notification

- **Width**: Max 400px
- **Padding**: 16px 20px
- **Radius**: 12px (0.75rem / rounded-lg)
- **Shadow**: var(--shadow-lg)
- **Position**: Top-right, 24px from edges
- **Variants**: Success, Error, Warning, Info (using semantic colors)
- **Auto-dismiss**: 5s (Success/Info), 7s (Warning/Error)

#### Alert Banner

- **Padding**: 16px 24px
- **Border Left**: 4px solid (variant color)
- **Background**: Variant subtle background
- **Close Button**: Size 20px, Color #757D83, Position top-right

---

### 12. Panels & Cards

#### Side Panel

- **Width**: 360px (Mobile: 100vw)
- **Background**: #FFFFFF
- **Shadow**: var(--shadow-xl)
- **Padding**: 24px
- **Header**:
  - Padding Bottom: 16px
  - Border Bottom: 1px solid #F2F3F4 (Gray-BG)

#### Modal

- **Max Width**: 600px (Small), 800px (Medium), 1000px (Large)
- **Background**: #FFFFFF
- **Border Radius**: 16px (1rem / rounded-xl)
- **Shadow**: var(--shadow-xl)
- **Overlay**: rgba(0, 14, 25, 0.5)
- **Padding**: 32px (Desktop), 24px (Mobile)

---

### 13. Accordion / FAQ

#### Accordion Item

- **Padding**: 16px 20px
- **Border**: 1px solid #DBDDDF (Gray-Line)
- **Border Radius**: 8px (0.5rem / rounded-base)
- **Margin Bottom**: 8px
- **States**:
  - Collapsed: Icon chevron-down, Content hidden
  - Expanded: Icon chevron-up, Background #F7F8F8 (Gray-BG Subtle), Content visible
  - Hover: Background #F7F8F8 (Gray-BG Subtle)

---

### 14. Loading States

#### Skeleton Loader

- **Background**: Linear gradient from #F2F3F4 to #DBDDDF
- **Animation**: Shimmer effect, 1.5s ease-in-out infinite
- **Border Radius**: Matches component (8px for cards, 4px for text lines)
- **Sizes**: Text 16px height, Title 24px height, Avatar circular/square matching avatar sizes

#### Spinner

- **Size**: Small 16px, Medium 24px, Large 32px
- **Color**: #3384C6 (Blue-00) or current text color
- **Animation**: Rotate 360deg, 0.8s linear infinite

---

### 15. Empty States

#### Empty State Layout

- **Icon**: Size 64px, Color #B3B7BA (Gray-10), Style outline
- **Heading**: Font Urbanist, Size 24px, Weight 500, Color #333E47 (Gray-30)
- **Description**: Font Inter, Size 16px, Weight 400, Color #757D83 (Gray-20), Max-width 400px
- **Action Button**: Primary or Secondary button
- **Spacing**:
  - Icon → Heading: 24px
  - Heading → Description: 12px
  - Description → Button: 32px

---

### 16. Special Effects

#### Focus Ring

```css
--focus-ring: 0 0 0 3px rgba(67, 171, 255, 0.1);
--focus-ring-error: 0 0 0 3px rgba(255, 67, 78, 0.1);
```

#### Backdrop Blur

```css
--backdrop-blur-sm: blur(4px);
--backdrop-blur-base: blur(8px);
--backdrop-blur-md: blur(12px);
--backdrop-blur-lg: blur(16px);
```

---

## Паттерны

### Dashboard Layouts

#### Grid Dashboard

- **Grid**: 3 columns (Desktop), 2 columns (Tablet), 1 column (Mobile)
- **Card Spacing**: 24px gap
- **Responsive**: Breakpoints: 1024px (Desktop), 768px (Tablet), 320px (Mobile)

#### Sidebar + Content

- **Sidebar Width**: 240px (Desktop), Collapsed 64px, Hidden on Mobile
- **Content Area**: Flex-grow with max-width 1440px
- **Gap**: 0 (no gap between sidebar and content)
- **Responsive**: Mobile: Sidebar becomes drawer overlay

---

### Form Patterns

#### Single Column Form

- **Max Width**: 600px centered
- **Field Spacing**: 24px between fields
- **Button Group**: Margin-top 32px, Primary button right, Secondary left
- **Layout**: Vertical stack with consistent field widths

#### Multi Column Form

- **Grid**: 2 columns (Desktop), 1 column (Mobile)
- **Full Width Fields**: Textarea, Rich text editor, File upload
- **Responsive**: Breakpoint 768px switches to single column

#### Wizard / Stepper Form

- **Steps Indicator**: Height 48px, Background #F7F8F8, Border-bottom 1px solid #DBDDDF
- **Content Area**: Padding 32px, Min-height 400px
- **Navigation**: Fixed bottom, Padding 16px, Background #FFFFFF, Shadow var(--shadow-sm)
- **Progress**: Active step #3384C6, Completed #00C853, Pending #B3B7BA

---

### Data Visualization

#### Dashboard Card with Chart

- **Header**:
  - Title: Font Urbanist, Size 20px, Weight 500, Color #000E19
  - Subtitle: Font Inter, Size 14px, Weight 400, Color #757D83
  - Actions: Icon buttons or dropdown, Size 32px
- **Chart Area**: Padding 24px, Min-height 300px, Background #FFFFFF
- **Footer**: Padding 16px, Border-top 1px solid #F2F3F4, Font 12px, Color #757D83

#### Table with Filters

- **Filter Bar**:
  - Height: 64px
  - Background: #F7F8F8 (Gray-BG Subtle)
  - Padding: 12px 16px
  - Border Bottom: 1px solid #DBDDDF (Gray-Line)
- **Table**: See Table component specifications
- **Pagination**: Height 48px, Padding 12px 16px, Border-top 1px solid #F2F3F4

---

## Состояния

### Interactive States

#### Default
- Standard appearance with base colors
- Cursor: pointer (for interactive elements)
- Transition: all 0.2s ease-in-out

#### Hover
- Background lightens or darkens by 5-10%
- Shadow increases (if applicable)
- Cursor: pointer
- Smooth transition

#### Active/Focus
- Border: 2px solid #43ABFF (Blue-10)
- Focus ring: var(--focus-ring)
- Scale: 0.98 (for buttons)
- Outline: none (use custom focus ring instead)

#### Disabled
- Opacity: 0.5-0.6
- Cursor: not-allowed
- Background: #F2F3F4 (Gray-BG)
- Color: #B3B7BA (Gray-10)

#### Loading
- Spinner or skeleton loader
- Opacity: 0.7
- Cursor: wait
- Pointer-events: none

#### Error
- Border: 1px solid #FF434E (Red)
- Background: #FFF4F4 (Red-Subtle-2)
- Focus ring: var(--focus-ring-error)
- Icon: Alert Circle, Color #FF434E

#### Success
- Border: 1px solid #00C853 (Success)
- Background: #E8F5E9 (Success-bg)
- Icon: Check Circle, Color #00C853

---

## Иконки

### Icon System

- **Library**: Lucide Icons / Heroicons / Feather Icons (choose one for consistency)
- **Sizes**:
  - XS: 12px
  - SM: 16px
  - Base: 20px
  - MD: 24px
  - LG: 32px
  - XL: 48px
- **Stroke Width**: 2px (default), 1.5px (thin), 2.5px (bold)
- **Style**: Outline (preferred), Solid (for filled states)
- **Color**: Inherits text color by default, can use semantic colors

### Common Icons

| Название | Использование | Размер по умолчанию |
|----------|---------------|---------------------|
| Search | Поисковые поля, поиск по контенту | 20px |
| Close / X | Закрытие модальных окон, удаление тегов | 20px |
| Chevron Down | Выпадающие списки, accordion | 16px |
| Arrow Right | Навигация, ссылки "Подробнее" | 16px |
| Check | Успешные действия, чекбоксы | 20px |
| Alert Circle | Предупреждения, информационные сообщения | 20px |
| X Circle | Ошибки, валидация форм | 20px |
| Menu / Hamburger | Мобильное меню, навигация | 24px |
| User | Профиль пользователя, аватары | 20px |
| Settings | Настройки, параметры | 20px |
| Plus | Добавление элементов, создание | 20px |
| Trash | Удаление элементов | 20px |
| Edit / Pencil | Редактирование контента | 20px |

---

## Как использовать эту дизайн-систему

### Для дизайнеров

1. **Цветовая палитра**: Используйте только цвета из утвержденной палитры. Для новых UI элементов выбирайте из Primary, Semantic или Neutral Colors.
2. **Типографика**: Применяйте Urbanist для заголовков и Inter для основного текста. Соблюдайте иерархию размеров шрифтов.
3. **Spacing**: Используйте шкалу отступов (8px, 16px, 24px, 32px и т.д.) для согласованности.
4. **Компоненты**: Не создавайте новые варианты компонентов без согласования с командой. Используйте существующие компоненты и их состояния.
5. **Файлы Figma/Sketch**: Импортируйте CSS переменные в дизайн-инструменты для автоматической синхронизации.

### Для разработчиков

1. **CSS Переменные**: Импортируйте все CSS переменные в ваш проект. Используйте `var(--color-primary)` вместо хардкода цветов.
2. **Компонентная библиотека**: Создайте переиспользуемые React/Vue компоненты на основе спецификаций компонентов.
3. **Responsive Design**: Используйте брейкпоинты: 320px (Mobile), 768px (Tablet), 1024px (Desktop), 1440px (Large Desktop).
4. **Accessibility**: Соблюдайте контрастность WCAG AA (минимум 4.5:1 для текста), используйте семантический HTML и ARIA атрибуты.
5. **Performance**: Оптимизируйте шрифты (используйте font-display: swap), ленивая загрузка изображений, минификация CSS.

```css
/* Пример использования переменных */
.button-primary {
  background-color: var(--color-primary);
  color: var(--color-white);
  padding: var(--space-3) var(--space-6);
  border-radius: var(--radius-base);
  font-size: var(--font-size-base);
  font-weight: var(--font-weight-medium);
  box-shadow: var(--shadow-button);
  transition: all 0.2s ease-in-out;
}

.button-primary:hover {
  background-color: var(--color-primary-hover);
  box-shadow: var(--shadow-button-hover);
}
```

### Для продуктовой команды

1. **Консистентность UX**: Все новые фичи должны использовать компоненты из дизайн-системы для единообразного пользовательского опыта.
2. **Скорость разработки**: Использование готовых компонентов ускоряет разработку и снижает количество багов.
3. **Коммуникация**: При создании требований ссылайтесь на конкретные компоненты (например, "использовать Primary Button Large").
4. **Обратная связь**: Если существующие компоненты не покрывают ваши потребности, инициируйте обсуждение с дизайн и dev командами.
5. **Документация**: Этот документ - единый источник правды. При несоответствии между макетом и дизайн-системой, приоритет у дизайн-системы.

---

## Поддержка и обновления

**Версия**: 3.0
**Последнее обновление**: 2025
**Контакты**: Для вопросов и предложений обращайтесь к дизайн-команде

### Changelog

- **v3.0** - Полная переработка дизайн-системы с новой цветовой палитрой Blue-Gray и обновленной типографикой
- Добавлены компоненты: Charts, Loading States, Empty States
- Улучшена доступность и responsive дизайн

---
