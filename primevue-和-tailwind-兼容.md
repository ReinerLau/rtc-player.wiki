# 解决

在 assets/css 中新建 tailwind.css
```css
@layer tailwind-base, primevue, tailwind-utilities;

@layer tailwind-base {
  @tailwind base;
}

@layer tailwind-utilities {
  @tailwind components;
  @tailwind utilities;
}
```

# 参考

- https://primevue.org/csslayer#tailwind