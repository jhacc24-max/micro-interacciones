# Equivalencias nativas (léelo solo en Android Compose o Windows WinUI)

Mismos tiempos que la biblioteca: toque 100 ms, rápida 180, base 300, amplia 460; resorte = `spring(dampingRatio = 0.6f, stiffness = 400f)` en Compose; en WinUI `SpringVector3NaturalMotionAnimation` (DampingRatio 0.6). Respeta "reducir movimiento": Compose `Settings.Global.ANIMATOR_DURATION_SCALE == 0`; WinUI `UISettings.AnimationsEnabled`.

| n | Android (Jetpack Compose) | Windows (WinUI 3) |
|---|---|---|
| 01 | `DropdownMenu` anidado; retrasa el cierre 300 ms si el puntero va hacia el submenú (`pointerInput`) | `MenuFlyoutSubItem` ya trae el retardo |
| 02 | `Modifier.pointerInput { detectTapGestures(onPress = { … awaitRelease() }) }` + `animateFloatAsState(tween(2000))`, vacía con `tween(200)`; `HapticFeedbackType.LongPress` | `PointerPressed/Released` + `DoubleAnimation` 2 s / 0,2 s en un `Rectangle` de fondo |
| 03 | `RoundedCornerShape(outer - padding)` en el hijo | `CornerRadius` del hijo = exterior − `Padding` |
| 04 | `TextStyle(fontFeatureSettings = "tnum")` | `Typography.NumeralAlignment="Tabular"` o fuente con `tnum` |
| 05 | `DropdownMenu` (ya escala desde el ancla) + `TransformOrigin` del botón | `MenuFlyout` con `Placement` y `ShowAttachedFlyout` desde el botón |
| 06 | `animateFloatAsState` escala 1→1,35→1 al cambiar el número | `ScaleTransition` / `Storyboard` 1→1,35→1 |
| 07 | `SharedTransitionLayout` + `sharedBounds` | `ConnectedAnimationService` |
| 08 | `Crossfade` + `Modifier.blur()` (Android 12+) | `ImplicitAnimations` con opacidad y escala; desenfoque con `Win2D GaussianBlurEffect` |
| 09 | `LazyColumn` ya estira en Android 12+ (overscroll stretch) | `ScrollViewer` con `IsScrollInertiaEnabled`; rebote propio con `InteractionTracker` |
| 10 | `Dialog` + `Modifier.blur(8.dp)` y `scale(0.97f)` en el fondo | `ContentDialog` + `SmokeLayer`; escala del fondo con `Compositor` |
| 11 | `Canvas` con círculo que crece desde el botón (`animateFloatAsState`) sobre una captura | `CompositionEllipseGeometry` como máscara desde el botón |
| 12-13 | ver animacion-texto (en nativo: `AnimatedContent` por dígito) | ver animacion-texto |
| 14 | `Modifier.draggable` + `graphicsLayer { scaleX = 1.03f; shadowElevation = 16f }`; librería `sh.calvin.reorderable` | `ListView CanReorderItems="True"` + `Translation` y sombra |
| 15 | `Row(horizontalArrangement = spacedBy(animateDpAsState(-14→4)))` | `StackPanel Spacing` animado |
| 16 | `SnackbarHost` apilado propio con `animateItem()` | `InfoBar` / `TeachingTip` apilados |
| 17 | `SwipeToDismissBox` | `SwipeControl` |
| 18 | `Canvas` con `drawArc` + `PathMeasure` para el check | `AnimatedVisualPlayer` (Lottie) o `Path` con `StrokeDashOffset` |
| 19 | `HorizontalPager` + `graphicsLayer` con `pageOffset` | `FlipView`/`ItemsRepeater` + `ExpressionAnimation` |
| 20 | `LazyColumn` + `Modifier.animateItem()` | `ListView` (ya anima con `RepositionThemeTransition`) |
| 21 | `TabRow` (indicador ya se desliza) | `SelectorBar` / `NavigationView` (indicador animado) |
| 22 | `AnimatedVisibility` con `delayMillis = i * 200` (tope 6) | `EntranceThemeTransition IsStaggeringEnabled="True"` |
| 23 | actualizar el estado antes de la llamada; revertir en `catch` | igual, con `x:Bind` |
| 24 | `Animatable` offset −8…8 dp en 400 ms + `HapticFeedbackType.Reject` | `Storyboard` `TranslateX` −8…8 en 400 ms |
| 25 | `TooltipBox` (ya maneja el retardo) | `ToolTipService.InitialShowDelay` 500 ms; siguientes, 0 |
| 26 | `Modifier.graphicsLayer { scale = if (presionado) .96f else 1f }` con `interactionSource.collectIsPressedAsState()` | `PointerPressed` → `Scale` 0,96 con `SpringVector3NaturalMotionAnimation` |
| 27 | estado en el `Button`: `CircularProgressIndicator` pequeño y luego ícono check con `AnimatedContent` | `ProgressRing` dentro del `Button`, luego `FontIcon` check |
| 28 | `SnackbarHost` con `actionLabel = "Deshacer"` | `InfoBar` o `TeachingTip` con botón Deshacer |
| 29 | validar en `onFocusChanged` (al perder el foco), limpiar el error en `onValueChange` | validar en `LostFocus`, limpiar en `TextChanged` |
| 30 | `Modifier.draggable2D` + `animateOffsetAsState(spring())` al entrar al radio del destino | `InteractionTracker` + `Snap` con `InertiaModifier` |
| 32 | `AnimatedContent(transitionSpec = slideInHorizontally { ±it } togetherWith slideOutHorizontally { ∓it })` | `Frame.Navigate` con `SlideNavigationTransitionInfo` (FromRight / FromLeft) |
| 33 | no aplica en celular | el sistema ya lo trae (Configuración del mouse: mostrar ubicación con Ctrl); en app, cursor grande propio |
| 34 | no aplica (táctil) | botón alineado a la esquina de la ventana, sin margen |
| 35 | Coil `placeholder` con miniatura + `crossfade(true)` | `Image` con `BitmapImage` miniatura y luego la grande con fundido |
| 36 | `Modifier.offset(x = tamaño * 0.08f)` en el ícono de play | `TranslateTransform X` del 8 % |
| 37 | `TextStyle(lineBreak = LineBreak.Heading)` | `TextBlock TextWrapping="WrapWholeWords"` y ancho ajustado |
| 38 | `Card(elevation = CardDefaults.cardElevation(2.dp))` sin borde | `ThemeShadow` con `Translation Z` en lugar de `BorderThickness` |
| 39 | `Modifier.drawWithContent { … Brush.verticalGradient … BlendMode.DstIn }` | `OpacityMask` con degradado en el `ScrollViewer` |
| 40 | `Column(verticalArrangement = spacedBy(4.dp))` por grupo y 22 dp entre grupos | `StackPanel Spacing="4"` por grupo y `Margin` 22 entre grupos |
| 41 | `VisualTransformation` que agrupa de a 4 | `TextChanging` que inserta espacios |
| 42 | aceptar todo en `onValueChange`; limpiar con `filter { it.isDigit() }` al perder el foco | limpiar en `LostFocus` con `Regex.Replace("\\D", "")` |
| 43 | `animateColorAsState(colorDeLaTarjeta)` compartido por las barras (`LinearProgressIndicator(color = tinte)`); tarjeta elegida con `border(2.dp, tinte)` | `SolidColorBrush` compartido en recursos, animado con `ColorAnimation`; tarjeta elegida con `BorderBrush` del mismo color |
| 31 | curva `FastOutSlowInEasing` o `CubicBezierEasing(.16f,1f,.3f,1f)` | `CubicBezierEasingFunction(0.16,1,0.3,1)` |
