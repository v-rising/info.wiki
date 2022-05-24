Type: Engine.Console.Unity.UIHelper.ConsoleInputField:
	Base Class: 
		UnityEngine.UI.Selectable

	Interfaces:
		UnityEngine.EventSystems.IUpdateSelectedHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IBeginDragHandler
		UnityEngine.EventSystems.IDragHandler
		UnityEngine.EventSystems.IEndDragHandler
		UnityEngine.EventSystems.IPointerClickHandler
		UnityEngine.EventSystems.ISubmitHandler
		UnityEngine.UI.ICanvasElement

	Nested Types:
		Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput
		Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent
		Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent
		Engine.Console.Unity.UIHelper.ConsoleInputField/EditState
		Engine.Console.Unity.UIHelper.ConsoleInputField/SetPropertyUtility
		Engine.Console.Unity.UIHelper.ConsoleInputField/<CaretBlink>d__85
		Engine.Console.Unity.UIHelper.ConsoleInputField/<MouseDragOutsideRect>d__102

	Static Field: kSeparators
		Type: System.Char[]
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: kVScrollSpeed
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.1

	Static Field: kHScrollSpeed
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.05

	Field: m_TextComponent
		Type: UnityEngine.UI.Text
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: m_Placeholder
		Type: UnityEngine.UI.Graphic
		Offset in Defining Type: 0x100
		Has Default: False

	Field: m_CharacterLimit
		Type: System.Int32
		Offset in Defining Type: 0x108
		Has Default: False

	Field: m_EndEdit
		Type: Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent
		Offset in Defining Type: 0x110
		Has Default: False

	Field: m_OnValueChange
		Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent
		Offset in Defining Type: 0x118
		Has Default: False

	Field: m_OnValidateInput
		Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput
		Offset in Defining Type: 0x120
		Has Default: False

	Field: m_SelectionColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x128
		Has Default: False

	Field: m_Text
		Type: System.String
		Offset in Defining Type: 0x138
		Has Default: False

	Field: m_CaretBlinkRate
		Type: System.Single
		Offset in Defining Type: 0x140
		Has Default: False

	Field: m_CaretPosition
		Type: System.Int32
		Offset in Defining Type: 0x144
		Has Default: False

	Field: m_CaretSelectPosition
		Type: System.Int32
		Offset in Defining Type: 0x148
		Has Default: False

	Field: caretRectTrans
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x150
		Has Default: False

	Field: m_CursorVerts
		Type: UnityEngine.UIVertex[]
		Offset in Defining Type: 0x158
		Has Default: False

	Field: m_InputTextCache
		Type: UnityEngine.TextGenerator
		Offset in Defining Type: 0x160
		Has Default: False

	Field: m_CachedInputRenderer
		Type: UnityEngine.CanvasRenderer
		Offset in Defining Type: 0x168
		Has Default: False

	Field: m_PreventFontCallback
		Type: System.Boolean
		Offset in Defining Type: 0x170
		Has Default: False

	Field: m_Vbo
		Type: System.Collections.Generic.List`1<UnityEngine.UIVertex>
		Offset in Defining Type: 0x178
		Has Default: False

	Field: m_AllowInput
		Type: System.Boolean
		Offset in Defining Type: 0x180
		Has Default: False

	Field: m_ShouldActivateNextUpdate
		Type: System.Boolean
		Offset in Defining Type: 0x181
		Has Default: False

	Field: m_UpdateDrag
		Type: System.Boolean
		Offset in Defining Type: 0x182
		Has Default: False

	Field: m_DragPositionOutOfBounds
		Type: System.Boolean
		Offset in Defining Type: 0x183
		Has Default: False

	Field: m_CaretVisible
		Type: System.Boolean
		Offset in Defining Type: 0x184
		Has Default: False

	Field: m_BlinkCoroutine
		Type: UnityEngine.Coroutine
		Offset in Defining Type: 0x188
		Has Default: False

	Field: m_BlinkStartTime
		Type: System.Single
		Offset in Defining Type: 0x190
		Has Default: False

	Field: m_DrawStart
		Type: System.Int32
		Offset in Defining Type: 0x194
		Has Default: False

	Field: m_DrawEnd
		Type: System.Int32
		Offset in Defining Type: 0x198
		Has Default: False

	Field: m_DragCoroutine
		Type: UnityEngine.Coroutine
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: m_OriginalText
		Type: System.String
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: m_WasCanceled
		Type: System.Boolean
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: m_HasDoneFocusTransition
		Type: System.Boolean
		Offset in Defining Type: 0x1B1
		Has Default: False

	Field: _CaretMesh
		Type: UnityEngine.Mesh
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: _CaretMeshVertices
		Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: _CaretMeshColors
		Type: System.Collections.Generic.List`1<UnityEngine.Color>
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: _CaretMeshTriangles
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: m_ProcessingEvent
		Type: UnityEngine.Event
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: BlockedChars
		Type: System.Collections.Generic.List`1<System.Char>
		Offset in Defining Type: 0x1E0
		Has Default: False

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040AA7C0
		Ram Offset 0x1840ab9c0
		Virtual Method Slot: 65535

	Method: get_cachedInputTextGenerator:
		Accessibility: Family
		Return Type: UnityEngine.TextGenerator
		File Offset 0x040AAAE0
		Ram Offset 0x1840abce0
		Virtual Method Slot: 65535

	Method: get_text:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x012BA3C0
		Ram Offset 0x1812bb5c0
		Virtual Method Slot: 65535

	Method: set_text:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AB040
		Ram Offset 0x1840ac240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_isFocused:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022B4920
		Ram Offset 0x1822b5b20
		Virtual Method Slot: 65535

	Method: get_caretBlinkRate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03B2EFF0
		Ram Offset 0x183b301f0
		Virtual Method Slot: 65535

	Method: set_caretBlinkRate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AACA0
		Ram Offset 0x1840abea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_textComponent:
		Accessibility: Public
		Return Type: UnityEngine.UI.Text
		File Offset 0x00E22C50
		Ram Offset 0x180e23e50
		Virtual Method Slot: 65535

	Method: set_textComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AAFF0
		Ram Offset 0x1840ac1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.UI.Text
			Default Value: 
	Method: get_placeholder:
		Accessibility: Public
		Return Type: UnityEngine.UI.Graphic
		File Offset 0x01135300
		Ram Offset 0x181136500
		Virtual Method Slot: 65535

	Method: set_placeholder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AAF70
		Ram Offset 0x1840ac170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.UI.Graphic
			Default Value: 
	Method: get_selectionColor:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x040AAC80
		Ram Offset 0x1840abe80
		Virtual Method Slot: 65535

	Method: set_selectionColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AAFC0
		Ram Offset 0x1840ac1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Color
			Default Value: 
	Method: get_onEndEdit:
		Accessibility: Public
		Return Type: Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent
		File Offset 0x00E22F90
		Ram Offset 0x180e24190
		Virtual Method Slot: 65535

	Method: set_onEndEdit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AAE80
		Ram Offset 0x1840ac080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent
			Default Value: 
	Method: get_onValueChange:
		Accessibility: Public
		Return Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent
		File Offset 0x011DC610
		Ram Offset 0x1811dd810
		Virtual Method Slot: 65535

	Method: set_onValueChange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AAF20
		Ram Offset 0x1840ac120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent
			Default Value: 
	Method: get_onValidateInput:
		Accessibility: Public
		Return Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput
		File Offset 0x011DA2F0
		Ram Offset 0x1811db4f0
		Virtual Method Slot: 65535

	Method: set_onValidateInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AAED0
		Ram Offset 0x1840ac0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput
			Default Value: 
	Method: get_characterLimit:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B39450
		Ram Offset 0x183b3a650
		Virtual Method Slot: 65535

	Method: set_characterLimit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AADB0
		Ram Offset 0x1840abfb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_wasCanceled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x040AAC90
		Ram Offset 0x1840abe90
		Virtual Method Slot: 65535

	Method: ClampPos:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040A4CC0
		Ram Offset 0x1840a5ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: System.Int32
			Default Value: 
	Method: get_caretPositionInternal:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x040AAB60
		Ram Offset 0x1840abd60
		Virtual Method Slot: 65535

	Method: set_caretPositionInternal:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040AAD10
		Ram Offset 0x1840abf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_caretSelectPositionInternal:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x040AAB90
		Ram Offset 0x1840abd90
		Virtual Method Slot: 65535

	Method: set_caretSelectPositionInternal:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040AAD60
		Ram Offset 0x1840abf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_hasSelection:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x040AAC20
		Ram Offset 0x1840abe20
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040A8A30
		Ram Offset 0x1840a9c30
		Virtual Method Slot: 5

	Method: OnDisable:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040A85B0
		Ram Offset 0x1840a97b0
		Virtual Method Slot: 7

	Method: CaretBlink:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x040A4C50
		Ram Offset 0x1840a5e50
		Virtual Method Slot: 65535

	Method: SetCaretVisible:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A9800
		Ram Offset 0x1840aaa00
		Virtual Method Slot: 65535

	Method: SetCaretActive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A9680
		Ram Offset 0x1840aa880
		Virtual Method Slot: 65535

	Method: OnFocus:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040A8ED0
		Ram Offset 0x1840aa0d0
		Virtual Method Slot: 65535

	Method: SelectAll:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040A8ED0
		Ram Offset 0x1840aa0d0
		Virtual Method Slot: 65535

	Method: MoveTextEnd:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A83B0
		Ram Offset 0x1840a95b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: shift
			Type: System.Boolean
			Default Value: 
	Method: MoveTextStart:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A8490
		Ram Offset 0x1840a9690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: shift
			Type: System.Boolean
			Default Value: 
	Method: get_clipboard:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x040AABC0
		Ram Offset 0x1840abdc0
		Virtual Method Slot: 65535

	Method: set_clipboard:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040AAE00
		Ram Offset 0x1840ac000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: LateUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040A7A20
		Ram Offset 0x1840a8c20
		Virtual Method Slot: 50

	Method: ScreenToLocal:
		Accessibility: Public
		Return Type: UnityEngine.Vector2
		File Offset 0x040A9250
		Ram Offset 0x1840aa450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: screen
			Type: UnityEngine.Vector2
			Default Value: 
	Method: GetUnclampedCharacterLineFromPosition:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 1:
			Name: generator
			Type: UnityEngine.TextGenerator
			Default Value: 
	Method: GetCharacterIndexFromPosition:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x040A6B70
		Ram Offset 0x1840a7d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector2
			Default Value: 
	Method: MayDrag:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x040A7DA0
		Ram Offset 0x1840a8fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnBeginDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A8550
		Ram Offset 0x1840a9750
		Virtual Method Slot: 51

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A8780
		Ram Offset 0x1840a9980
		Virtual Method Slot: 52

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: MouseDragOutsideRect:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x040A7E60
		Ram Offset 0x1840a9060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnEndDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A8C00
		Ram Offset 0x1840a9e00
		Virtual Method Slot: 53

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerDown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A8F70
		Ram Offset 0x1840aa170
		Virtual Method Slot: 32

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: KeyPressed:
		Accessibility: Family
		Return Type: Engine.Console.Unity.UIHelper.ConsoleInputField/EditState
		File Offset 0x040A7430
		Ram Offset 0x1840a8630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: evt
			Type: UnityEngine.Event
			Default Value: 
	Method: IsValidChar:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x040A7380
		Ram Offset 0x1840a8580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: System.Char
			Default Value: 
	Method: ProcessEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A9230
		Ram Offset 0x1840aa430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: UnityEngine.Event
			Default Value: 
	Method: OnUpdateSelected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A9170
		Ram Offset 0x1840aa370
		Virtual Method Slot: 54

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: GetSelectedString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x040A6F70
		Ram Offset 0x1840a8170
		Virtual Method Slot: 65535

	Method: FindtNextWordBegin:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x040A56C0
		Ram Offset 0x1840a68c0
		Virtual Method Slot: 65535

	Method: MoveRight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A80E0
		Ram Offset 0x1840a92e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: shift
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: ctrl
			Type: System.Boolean
			Default Value: 
	Method: FindtPrevWordBegin:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x040A57D0
		Ram Offset 0x1840a69d0
		Virtual Method Slot: 65535

	Method: MoveLeft:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A7EF0
		Ram Offset 0x1840a90f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: shift
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: ctrl
			Type: System.Boolean
			Default Value: 
	Method: DetermineCharacterLine:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: charPos
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: generator
			Type: UnityEngine.TextGenerator
			Default Value: 
	Method: LineUpCharacterPosition:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x040A7C60
		Ram Offset 0x1840a8e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: originalPos
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: goToFirstChar
			Type: System.Boolean
			Default Value: 
	Method: LineDownCharacterPosition:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x040A7A60
		Ram Offset 0x1840a8c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: originalPos
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: goToLastChar
			Type: System.Boolean
			Default Value: 
	Method: Delete:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A53B0
		Ram Offset 0x1840a65b0
		Virtual Method Slot: 65535

	Method: ForwardSpace:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A58C0
		Ram Offset 0x1840a6ac0
		Virtual Method Slot: 65535

	Method: Backspace:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A4A70
		Ram Offset 0x1840a5c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ctrl
			Type: System.Boolean
			Default Value: 
	Method: InsertText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A70D0
		Ram Offset 0x1840a82d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: s
			Type: System.String
			Default Value: 
	Method: Insert:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A7140
		Ram Offset 0x1840a8340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: System.Char
			Default Value: 
	Method: SendOnValueChangedAndUpdateLabel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A95D0
		Ram Offset 0x1840aa7d0
		Virtual Method Slot: 65535

	Method: SendOnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A9630
		Ram Offset 0x1840aa830
		Virtual Method Slot: 65535

	Method: SendOnSubmit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040A9580
		Ram Offset 0x1840aa780
		Virtual Method Slot: 65535

	Method: Append:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040A4260
		Ram Offset 0x1840a5460
		Virtual Method Slot: 55

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
	Method: Append:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040A42E0
		Ram Offset 0x1840a54e0
		Virtual Method Slot: 56

		Parameter 0:
			Name: input
			Type: System.Char
			Default Value: 
	Method: UpdateLabel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AA1E0
		Ram Offset 0x1840ab3e0
		Virtual Method Slot: 65535

	Method: IsSelectionVisible:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x040A72B0
		Ram Offset 0x1840a84b0
		Virtual Method Slot: 65535

	Method: GetLineStartPosition:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x040A6E60
		Ram Offset 0x1840a8060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gen
			Type: UnityEngine.TextGenerator
			Default Value: 
		Parameter 1:
			Name: line
			Type: System.Int32
			Default Value: 
	Method: GetLineEndPosition:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x040A6DA0
		Ram Offset 0x1840a7fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gen
			Type: UnityEngine.TextGenerator
			Default Value: 
		Parameter 1:
			Name: line
			Type: System.Int32
			Default Value: 
	Method: SetDrawRangeToContainCaretPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A9840
		Ram Offset 0x1840aaa40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gen
			Type: UnityEngine.TextGenerator
			Default Value: 
		Parameter 1:
			Name: caretPos
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: drawStart
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: drawEnd
			Type: System.Int32
			Default Value: 
	Method: MarkGeometryAsDirty:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A7D40
		Ram Offset 0x1840a8f40
		Virtual Method Slot: 65535

	Method: Rebuild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A9240
		Ram Offset 0x1840aa440
		Virtual Method Slot: 57

		Parameter 0:
			Name: update
			Type: UnityEngine.UI.CanvasUpdate
			Default Value: 
	Method: UpdateGeometry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A9B40
		Ram Offset 0x1840aad40
		Virtual Method Slot: 65535

	Method: AssignPositioningIfNeeded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A4390
		Ram Offset 0x1840a5590
		Virtual Method Slot: 65535

	Method: OnFillVBO:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A8C30
		Ram Offset 0x1840a9e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vbo
			Type: System.Collections.Generic.List`1<UnityEngine.UIVertex>
			Default Value: 
	Method: GenerateCursor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A5A10
		Ram Offset 0x1840a6c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vbo
			Type: System.Collections.Generic.List`1<UnityEngine.UIVertex>
			Default Value: 
		Parameter 1:
			Name: roundingOffset
			Type: UnityEngine.Vector2
			Default Value: 
	Method: CreateCursorVerts:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A4D00
		Ram Offset 0x1840a5f00
		Virtual Method Slot: 65535

	Method: SumLineHeights:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x040A9A00
		Ram Offset 0x1840aac00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: endLine
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: generator
			Type: UnityEngine.TextGenerator
			Default Value: 
	Method: GenerateHightlight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A6280
		Ram Offset 0x1840a7480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vbo
			Type: System.Collections.Generic.List`1<UnityEngine.UIVertex>
			Default Value: 
		Parameter 1:
			Name: roundingOffset
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ActivateInputField:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A40E0
		Ram Offset 0x1840a52e0
		Virtual Method Slot: 65535

	Method: ActivateInputFieldInternal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040A3F10
		Ram Offset 0x1840a5110
		Virtual Method Slot: 65535

	Method: OnSelect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A9100
		Ram Offset 0x1840aa300
		Virtual Method Slot: 36

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A8F40
		Ram Offset 0x1840aa140
		Virtual Method Slot: 58

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: DeactivateInputField:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A4F20
		Ram Offset 0x1840a6120
		Virtual Method Slot: 65535

	Method: OnDeselect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A8580
		Ram Offset 0x1840a9780
		Virtual Method Slot: 37

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: OnSubmit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A9120
		Ram Offset 0x1840aa320
		Virtual Method Slot: 59

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: DoStateTransition:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x040A5690
		Ram Offset 0x1840a6890
		Virtual Method Slot: 26

		Parameter 0:
			Name: state
			Type: UnityEngine.UI.Selectable/SelectionState
			Default Value: 
		Parameter 1:
			Name: instant
			Type: System.Boolean
			Default Value: 
	Method: GraphicUpdateComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 48

	Method: LayoutComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 47

	Method: get_caretPosition:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x040AAB60
		Ram Offset 0x1840abd60
		Virtual Method Slot: 65535

	Method: set_caretPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AAD10
		Ram Offset 0x1840abf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_caretSelectPos:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x040AAB90
		Ram Offset 0x1840abd90
		Virtual Method Slot: 65535

	Method: set_caretSelectPos:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AAD60
		Ram Offset 0x1840abf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: AddSelectedTextToEnd:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A41D0
		Ram Offset 0x1840a53d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: selection
			Type: System.String
			Default Value: 
	Method: SetCaretPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A9750
		Ram Offset 0x1840aa950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: System.Int32
			Default Value: 
	Method: DeleteTextAtEnd:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A5070
		Ram Offset 0x1840a6270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040AA740
		Ram Offset 0x1840ab940
		Virtual Method Slot: 65535

	Method: UnityEngine.UI.ICanvasElement.get_transform:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x036C5C80
		Ram Offset 0x1836c6e80
		Virtual Method Slot: 46
