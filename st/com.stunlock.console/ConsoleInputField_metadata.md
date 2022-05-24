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
		File Offset 0x0286DD00
		Ram Offset 0x18286e900
		Virtual Method Slot: 65535

	Method: get_cachedInputTextGenerator:
		Accessibility: Family
		Return Type: UnityEngine.TextGenerator
		File Offset 0x0286E020
		Ram Offset 0x18286ec20
		Virtual Method Slot: 65535

	Method: get_text:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00D79D30
		Ram Offset 0x180d7a930
		Virtual Method Slot: 65535

	Method: set_text:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286E580
		Ram Offset 0x18286f180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_isFocused:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BD1170
		Ram Offset 0x180bd1d70
		Virtual Method Slot: 65535

	Method: get_caretBlinkRate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01FC2810
		Ram Offset 0x181fc3410
		Virtual Method Slot: 65535

	Method: set_caretBlinkRate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286E1E0
		Ram Offset 0x18286ede0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_textComponent:
		Accessibility: Public
		Return Type: UnityEngine.UI.Text
		File Offset 0x018BD370
		Ram Offset 0x1818bdf70
		Virtual Method Slot: 65535

	Method: set_textComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286E530
		Ram Offset 0x18286f130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.UI.Text
			Default Value: 
	Method: get_placeholder:
		Accessibility: Public
		Return Type: UnityEngine.UI.Graphic
		File Offset 0x018BD380
		Ram Offset 0x1818bdf80
		Virtual Method Slot: 65535

	Method: set_placeholder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286E4B0
		Ram Offset 0x18286f0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.UI.Graphic
			Default Value: 
	Method: get_selectionColor:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x0286E1C0
		Ram Offset 0x18286edc0
		Virtual Method Slot: 65535

	Method: set_selectionColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286E500
		Ram Offset 0x18286f100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Color
			Default Value: 
	Method: get_onEndEdit:
		Accessibility: Public
		Return Type: Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent
		File Offset 0x00BD11B0
		Ram Offset 0x180bd1db0
		Virtual Method Slot: 65535

	Method: set_onEndEdit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286E3C0
		Ram Offset 0x18286efc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent
			Default Value: 
	Method: get_onValueChange:
		Accessibility: Public
		Return Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent
		File Offset 0x00BD11C0
		Ram Offset 0x180bd1dc0
		Virtual Method Slot: 65535

	Method: set_onValueChange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286E460
		Ram Offset 0x18286f060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent
			Default Value: 
	Method: get_onValidateInput:
		Accessibility: Public
		Return Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput
		File Offset 0x007E7F90
		Ram Offset 0x1807e8b90
		Virtual Method Slot: 65535

	Method: set_onValidateInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286E410
		Ram Offset 0x18286f010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput
			Default Value: 
	Method: get_characterLimit:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FCCC80
		Ram Offset 0x181fcd880
		Virtual Method Slot: 65535

	Method: set_characterLimit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286E2F0
		Ram Offset 0x18286eef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_wasCanceled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0286E1D0
		Ram Offset 0x18286edd0
		Virtual Method Slot: 65535

	Method: ClampPos:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02868200
		Ram Offset 0x182868e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: System.Int32
			Default Value: 
	Method: get_caretPositionInternal:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x0286E0A0
		Ram Offset 0x18286eca0
		Virtual Method Slot: 65535

	Method: set_caretPositionInternal:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0286E250
		Ram Offset 0x18286ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_caretSelectPositionInternal:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x0286E0D0
		Ram Offset 0x18286ecd0
		Virtual Method Slot: 65535

	Method: set_caretSelectPositionInternal:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0286E2A0
		Ram Offset 0x18286eea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_hasSelection:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0286E160
		Ram Offset 0x18286ed60
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0286BF70
		Ram Offset 0x18286cb70
		Virtual Method Slot: 5

	Method: OnDisable:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0286BAF0
		Ram Offset 0x18286c6f0
		Virtual Method Slot: 7

	Method: CaretBlink:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x02868190
		Ram Offset 0x182868d90
		Virtual Method Slot: 65535

	Method: SetCaretVisible:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0286CD40
		Ram Offset 0x18286d940
		Virtual Method Slot: 65535

	Method: SetCaretActive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0286CBC0
		Ram Offset 0x18286d7c0
		Virtual Method Slot: 65535

	Method: OnFocus:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0286C410
		Ram Offset 0x18286d010
		Virtual Method Slot: 65535

	Method: SelectAll:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0286C410
		Ram Offset 0x18286d010
		Virtual Method Slot: 65535

	Method: MoveTextEnd:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286B8F0
		Ram Offset 0x18286c4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: shift
			Type: System.Boolean
			Default Value: 
	Method: MoveTextStart:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286B9D0
		Ram Offset 0x18286c5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: shift
			Type: System.Boolean
			Default Value: 
	Method: get_clipboard:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x0286E100
		Ram Offset 0x18286ed00
		Virtual Method Slot: 65535

	Method: set_clipboard:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0286E340
		Ram Offset 0x18286ef40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: LateUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0286AF60
		Ram Offset 0x18286bb60
		Virtual Method Slot: 50

	Method: ScreenToLocal:
		Accessibility: Public
		Return Type: UnityEngine.Vector2
		File Offset 0x0286C790
		Ram Offset 0x18286d390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: screen
			Type: UnityEngine.Vector2
			Default Value: 
	Method: GetUnclampedCharacterLineFromPosition:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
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
		File Offset 0x0286A0B0
		Ram Offset 0x18286acb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector2
			Default Value: 
	Method: MayDrag:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0286B2E0
		Ram Offset 0x18286bee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnBeginDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286BA90
		Ram Offset 0x18286c690
		Virtual Method Slot: 51

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286BCC0
		Ram Offset 0x18286c8c0
		Virtual Method Slot: 52

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: MouseDragOutsideRect:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x0286B3A0
		Ram Offset 0x18286bfa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnEndDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286C140
		Ram Offset 0x18286cd40
		Virtual Method Slot: 53

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerDown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286C4B0
		Ram Offset 0x18286d0b0
		Virtual Method Slot: 32

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: KeyPressed:
		Accessibility: Family
		Return Type: Engine.Console.Unity.UIHelper.ConsoleInputField/EditState
		File Offset 0x0286A970
		Ram Offset 0x18286b570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: evt
			Type: UnityEngine.Event
			Default Value: 
	Method: IsValidChar:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0286A8C0
		Ram Offset 0x18286b4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: System.Char
			Default Value: 
	Method: ProcessEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286C770
		Ram Offset 0x18286d370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: UnityEngine.Event
			Default Value: 
	Method: OnUpdateSelected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286C6B0
		Ram Offset 0x18286d2b0
		Virtual Method Slot: 54

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: GetSelectedString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x0286A4B0
		Ram Offset 0x18286b0b0
		Virtual Method Slot: 65535

	Method: FindtNextWordBegin:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02868C00
		Ram Offset 0x182869800
		Virtual Method Slot: 65535

	Method: MoveRight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0286B620
		Ram Offset 0x18286c220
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
		File Offset 0x02868D10
		Ram Offset 0x182869910
		Virtual Method Slot: 65535

	Method: MoveLeft:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0286B430
		Ram Offset 0x18286c030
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
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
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
		File Offset 0x0286B1A0
		Ram Offset 0x18286bda0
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
		File Offset 0x0286AFA0
		Ram Offset 0x18286bba0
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
		File Offset 0x028688F0
		Ram Offset 0x1828694f0
		Virtual Method Slot: 65535

	Method: ForwardSpace:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02868E00
		Ram Offset 0x182869a00
		Virtual Method Slot: 65535

	Method: Backspace:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02867FB0
		Ram Offset 0x182868bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ctrl
			Type: System.Boolean
			Default Value: 
	Method: InsertText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286A610
		Ram Offset 0x18286b210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: s
			Type: System.String
			Default Value: 
	Method: Insert:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0286A680
		Ram Offset 0x18286b280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: System.Char
			Default Value: 
	Method: SendOnValueChangedAndUpdateLabel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0286CB10
		Ram Offset 0x18286d710
		Virtual Method Slot: 65535

	Method: SendOnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0286CB70
		Ram Offset 0x18286d770
		Virtual Method Slot: 65535

	Method: SendOnSubmit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0286CAC0
		Ram Offset 0x18286d6c0
		Virtual Method Slot: 65535

	Method: Append:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028677A0
		Ram Offset 0x1828683a0
		Virtual Method Slot: 55

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
	Method: Append:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02867820
		Ram Offset 0x182868420
		Virtual Method Slot: 56

		Parameter 0:
			Name: input
			Type: System.Char
			Default Value: 
	Method: UpdateLabel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286D720
		Ram Offset 0x18286e320
		Virtual Method Slot: 65535

	Method: IsSelectionVisible:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0286A7F0
		Ram Offset 0x18286b3f0
		Virtual Method Slot: 65535

	Method: GetLineStartPosition:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0286A3A0
		Ram Offset 0x18286afa0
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
		File Offset 0x0286A2E0
		Ram Offset 0x18286aee0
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
		File Offset 0x0286CD80
		Ram Offset 0x18286d980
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
		File Offset 0x0286B280
		Ram Offset 0x18286be80
		Virtual Method Slot: 65535

	Method: Rebuild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286C780
		Ram Offset 0x18286d380
		Virtual Method Slot: 57

		Parameter 0:
			Name: update
			Type: UnityEngine.UI.CanvasUpdate
			Default Value: 
	Method: UpdateGeometry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0286D080
		Ram Offset 0x18286dc80
		Virtual Method Slot: 65535

	Method: AssignPositioningIfNeeded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028678D0
		Ram Offset 0x1828684d0
		Virtual Method Slot: 65535

	Method: OnFillVBO:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0286C170
		Ram Offset 0x18286cd70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vbo
			Type: System.Collections.Generic.List`1<UnityEngine.UIVertex>
			Default Value: 
	Method: GenerateCursor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02868F50
		Ram Offset 0x182869b50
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
		File Offset 0x02868240
		Ram Offset 0x182868e40
		Virtual Method Slot: 65535

	Method: SumLineHeights:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0286CF40
		Ram Offset 0x18286db40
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
		File Offset 0x028697C0
		Ram Offset 0x18286a3c0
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
		File Offset 0x02867620
		Ram Offset 0x182868220
		Virtual Method Slot: 65535

	Method: ActivateInputFieldInternal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02867450
		Ram Offset 0x182868050
		Virtual Method Slot: 65535

	Method: OnSelect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286C640
		Ram Offset 0x18286d240
		Virtual Method Slot: 36

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286C480
		Ram Offset 0x18286d080
		Virtual Method Slot: 58

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: DeactivateInputField:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02868460
		Ram Offset 0x182869060
		Virtual Method Slot: 65535

	Method: OnDeselect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286BAC0
		Ram Offset 0x18286c6c0
		Virtual Method Slot: 37

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: OnSubmit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286C660
		Ram Offset 0x18286d260
		Virtual Method Slot: 59

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.BaseEventData
			Default Value: 
	Method: DoStateTransition:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02868BD0
		Ram Offset 0x1828697d0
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 48

	Method: LayoutComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 47

	Method: get_caretPosition:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0286E0A0
		Ram Offset 0x18286eca0
		Virtual Method Slot: 65535

	Method: set_caretPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286E250
		Ram Offset 0x18286ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_caretSelectPos:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0286E0D0
		Ram Offset 0x18286ecd0
		Virtual Method Slot: 65535

	Method: set_caretSelectPos:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286E2A0
		Ram Offset 0x18286eea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: AddSelectedTextToEnd:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02867710
		Ram Offset 0x182868310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: selection
			Type: System.String
			Default Value: 
	Method: SetCaretPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286CC90
		Ram Offset 0x18286d890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: System.Int32
			Default Value: 
	Method: DeleteTextAtEnd:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028685B0
		Ram Offset 0x1828691b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0286DC80
		Ram Offset 0x18286e880
		Virtual Method Slot: 65535

	Method: UnityEngine.UI.ICanvasElement.get_transform:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x01BF7FE0
		Ram Offset 0x181bf8be0
		Virtual Method Slot: 46
