All **Controls** are easily customizable by inheriting the control class.

## Properties
- Text
- Font **SpriteFont**
- Background 
- Foreground
- Size: The **Size** is determined by the length of the control text.
- Position
- Parent.
- IsFocused
- Bounds: The **Bounds** are determined by the **Position** and **Size**

## Overrides
- OnKeyDown(Keys)
- OnMouseMove(Point)
- OnMouseHover()
- OnMouseLeave()
- OnClick()
- OnMouseClick()
- OnDraw(Time, SpriteBatch)
- OnUpdate(Time)
- OnFocused()
- OnLostFocus()
- OnKeyUp(Keys)
- OnHandleInput(InputSystem)

## Implemented Controls
- Button
- Label
- Timer
- TextBox