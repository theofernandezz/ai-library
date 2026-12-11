# Forms and touch UX

Read when building forms or mobile/touch interactions. Part of the `ui-engineering` skill.

## 📝 Forms UX (Web Design Guidelines)

### Labels & Placeholders

```tsx
// ❌ BAD - Placeholder as label (disappears on focus)
<input placeholder="Email address" />

// ✅ GOOD - Visible label + helpful placeholder
<div>
  <Label htmlFor="email">Email address</Label>
  <Input
    id="email"
    type="email"
    placeholder="you@example.com"
    aria-describedby="email-hint"
  />
  <p id="email-hint" className="text-sm text-muted-foreground">
    We'll never share your email
  </p>
</div>
```

### Error States

```tsx
// ❌ BAD - Generic error, no context
<Input className="border-red-500" />
<p className="text-red-500">Error</p>

// ✅ GOOD - Specific error, associated with field
<div>
  <Label htmlFor="password">Password</Label>
  <Input
    id="password"
    type="password"
    aria-invalid={!!error}
    aria-describedby={error ? "password-error" : undefined}
    className={cn(error && "border-destructive focus-visible:ring-destructive")}
  />
  {error && (
    <p id="password-error" role="alert" className="text-sm text-destructive mt-1">
      Password must be at least 8 characters
    </p>
  )}
</div>
```

### Form Submission Feedback

```tsx
// ✅ REQUIRED - Disable during submit, show loading state
<Button type="submit" disabled={isSubmitting}>
  {isSubmitting ? (
    <>
      <Loader2 className="mr-2 h-4 w-4 animate-spin" />
      Saving...
    </>
  ) : (
    "Save changes"
  )}
</Button>;

// ✅ REQUIRED - Success/error feedback after submit
{
  submitStatus === "success" && (
    <Alert variant="success">
      <CheckCircle className="h-4 w-4" />
      <AlertDescription>Changes saved successfully</AlertDescription>
    </Alert>
  );
}
```

### Input Types & Autocomplete

```tsx
// ✅ Use correct input types for mobile keyboards
<Input type="email" autoComplete="email" />           // Email keyboard
<Input type="tel" autoComplete="tel" />               // Phone keyboard
<Input type="url" autoComplete="url" />               // URL keyboard
<Input type="number" inputMode="numeric" />           // Number keyboard

// ✅ Use autocomplete for faster form filling
<Input name="name" autoComplete="name" />
<Input name="email" autoComplete="email" />
<Input name="street-address" autoComplete="street-address" />
<Input name="cc-number" autoComplete="cc-number" />
```

---

## 👆 Touch & Mobile UX

### Touch Target Sizes

```tsx
// ❌ BAD - Too small for touch (< 44px)
<button className="p-1 text-sm">×</button>

// ✅ GOOD - Minimum 44x44px touch target
<button className="min-h-[44px] min-w-[44px] p-2 flex items-center justify-center">
  <X className="h-5 w-5" />
  <span className="sr-only">Close</span>
</button>

// ✅ GOOD - Expand touch area without expanding visual
<button className="relative p-2 after:absolute after:inset-[-8px] after:content-['']">
  <Settings className="h-4 w-4" />
</button>
```

### Touch Feedback

```tsx
// ✅ REQUIRED - Visual feedback on touch
<button
  className={cn(
    "transition-all duration-150",
    // Touch feedback
    "active:scale-95 active:opacity-80",
    // Hover styles should be separated with media queries in CSS when needed
    "hover:bg-accent"
  )}
>
  Action
</button>

/* Optional CSS gate for hover-capable devices */
@media (hover: none) {
  .touch-no-hover:hover {
    background: inherit;
  }
}
```

### Swipe & Gestures

```tsx
// ✅ Use established gesture patterns
// - Swipe left/right: Delete, archive, actions
// - Pull down: Refresh
// - Swipe up: Dismiss
// - Long press: Context menu

// ✅ Always provide alternative (button) for gestures
<div className="flex items-center justify-between">
  <span>Item name</span>
  <DropdownMenu>
    <DropdownMenuTrigger asChild>
      <Button variant="ghost" size="icon">
        <MoreHorizontal className="h-4 w-4" />
      </Button>
    </DropdownMenuTrigger>
    <DropdownMenuContent>
      <DropdownMenuItem>Edit</DropdownMenuItem>
      <DropdownMenuItem className="text-destructive">Delete</DropdownMenuItem>
    </DropdownMenuContent>
  </DropdownMenu>
</div>
```

### Safe Areas (Notches & Home Indicators)

```css
/* ✅ Respect device safe areas */
.bottom-nav {
  padding-bottom: env(safe-area-inset-bottom);
}

.full-screen-modal {
  padding-top: env(safe-area-inset-top);
  padding-left: env(safe-area-inset-left);
  padding-right: env(safe-area-inset-right);
  padding-bottom: env(safe-area-inset-bottom);
}
```

```tsx
// Tailwind equivalent
<nav className="fixed bottom-0 pb-[env(safe-area-inset-bottom)]">
  {/* Bottom navigation */}
</nav>
```

### Prevent Accidental Actions

```tsx
// ✅ Confirm destructive actions
<AlertDialog>
  <AlertDialogTrigger asChild>
    <Button variant="destructive">Delete Account</Button>
  </AlertDialogTrigger>
  <AlertDialogContent>
    <AlertDialogHeader>
      <AlertDialogTitle>Are you absolutely sure?</AlertDialogTitle>
      <AlertDialogDescription>
        This action cannot be undone.
      </AlertDialogDescription>
    </AlertDialogHeader>
    <AlertDialogFooter>
      <AlertDialogCancel>Cancel</AlertDialogCancel>
      <AlertDialogAction className="bg-destructive">
        Delete
      </AlertDialogAction>
    </AlertDialogFooter>
  </AlertDialogContent>
</AlertDialog>

// ✅ Add spacing between destructive and safe actions
<div className="flex gap-4">  {/* gap-4 = 16px minimum */}
  <Button variant="outline">Cancel</Button>
  <Button variant="destructive">Delete</Button>
</div>
```

---
