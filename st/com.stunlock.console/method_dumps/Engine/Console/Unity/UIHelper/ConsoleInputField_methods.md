Type: ConsoleInputField


	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void .ctor()
		Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent submitEvent = new Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent()

		submitEvent..ctor()
		this.m_EndEdit = submitEvent
		Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent onChangeEvent = new Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent()

		onChangeEvent..ctor()
		this.m_OnValueChange = onChangeEvent
		ulong local5 = 0

		[instruction error - managed method being called is null]
		this.m_SelectionColor = local5
		System.String empty = System.String.Empty
		this.m_Text = empty
		this.m_CaretBlinkRate = 0.85
		System.Collections.Generic.List`1<UnityEngine.UIVertex> list = new System.Collections.Generic.List`1<UnityEngine.UIVertex>()

		list..ctor()
		this.m_Vbo = list
		this.m_OriginalText = ""
		System.Collections.Generic.List`1<UnityEngine.Vector3> list2 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list2..ctor()
		this._CaretMeshVertices = list2
		System.Collections.Generic.List`1<UnityEngine.Color> list3 = new System.Collections.Generic.List`1<UnityEngine.Color>()

		list3..ctor()
		this._CaretMeshColors = list3
		System.Collections.Generic.List`1<System.Int32> list4 = new System.Collections.Generic.List`1<System.Int32>()

		list4..ctor()
		this._CaretMeshTriangles = list4
		UnityEngine.Event event = new UnityEngine.Event()

		event..ctor()
		this.m_ProcessingEvent = event
		System.Collections.Generic.List`1<System.Char> list5 = new System.Collections.Generic.List`1<System.Char>()

		list5..ctor()
		this.BlockedChars = list5

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	UnityEngine.TextGenerator get_cachedInputTextGenerator()
		UnityEngine.TextGenerator m_InputTextCache = this.m_InputTextCache

		if (m_InputTextCache == 0)
		    UnityEngine.TextGenerator textGenerator = new UnityEngine.TextGenerator()

		    textGenerator..ctor()
		    this.m_InputTextCache = textGenerator
		endif
        
		return m_InputTextCache



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.String get_text()
		System.String m_Text = this.m_Text
		return m_Text



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_text(System.String value)
		System.String m_Text = this.m_Text

		System.Boolean boolean = System.String.Equals(m_Text, value) //(String a, String b)

		if (boolean == False)
		    this.m_Text = value
		    System.String m_Text2 = this.m_Text
		    System.Int32 m_stringLength = m_Text2.m_stringLength

		    if (this.m_CaretPosition > m_stringLength)
		        this.m_CaretSelectPosition = m_stringLength
		        this.m_CaretPosition = m_stringLength
		    endif
            
		    Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent m_OnValueChange = this.m_OnValueChange

		    if (m_OnValueChange == 0)
                goto INSN_18286F225
            endif
		    System.String m_Text3 = this.m_Text

		    m_OnValueChange.Invoke(m_Text3) //(T0 arg0)

		    INSN_18286F225:

		    this.UpdateLabel()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Boolean get_isFocused()
		System.Boolean m_AllowInput = this.m_AllowInput
		return m_AllowInput



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Single get_caretBlinkRate()
		System.Single m_CaretBlinkRate = this.m_CaretBlinkRate
		return m_CaretBlinkRate



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_caretBlinkRate(System.Single value)

		System.Boolean boolean = Engine.Console.Unity.UIHelper.ConsoleInputField/SetPropertyUtility.SetStruct<System.Single>()

		if (boolean != False)

		    if (this.m_AllowInput != False)

		        this.SetCaretActive()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	UnityEngine.UI.Text get_textComponent()
		UnityEngine.UI.Text m_TextComponent = this.m_TextComponent
		return m_TextComponent



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_textComponent(UnityEngine.UI.Text value)

		System.Boolean boolean = Engine.Console.Unity.UIHelper.ConsoleInputField/SetPropertyUtility.SetClass<UnityEngine.UI.Text>()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	UnityEngine.UI.Graphic get_placeholder()
		UnityEngine.UI.Graphic m_Placeholder = this.m_Placeholder
		return m_Placeholder



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_placeholder(UnityEngine.UI.Graphic value)

		System.Boolean boolean = Engine.Console.Unity.UIHelper.ConsoleInputField/SetPropertyUtility.SetClass<UnityEngine.UI.Graphic>()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	UnityEngine.Color get_selectionColor()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_selectionColor(UnityEngine.Color value)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent get_onEndEdit()
		Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent m_EndEdit = this.m_EndEdit
		return m_EndEdit



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_onEndEdit(Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent value)

		System.Boolean boolean = Engine.Console.Unity.UIHelper.ConsoleInputField/SetPropertyUtility.SetClass<Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent>()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent get_onValueChange()
		Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent m_OnValueChange = this.m_OnValueChange
		return m_OnValueChange



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_onValueChange(Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent value)

		System.Boolean boolean = Engine.Console.Unity.UIHelper.ConsoleInputField/SetPropertyUtility.SetClass<Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent>()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput get_onValidateInput()
		Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput m_OnValidateInput = this.m_OnValidateInput
		return m_OnValidateInput



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_onValidateInput(Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput value)

		System.Boolean boolean = Engine.Console.Unity.UIHelper.ConsoleInputField/SetPropertyUtility.SetClass<Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput>()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Int32 get_characterLimit()
		System.Int32 m_CharacterLimit = this.m_CharacterLimit
		return m_CharacterLimit



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_characterLimit(System.Int32 value)

		System.Boolean boolean = Engine.Console.Unity.UIHelper.ConsoleInputField/SetPropertyUtility.SetStruct<System.Int32>()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Boolean get_wasCanceled()
		System.Boolean m_WasCanceled = this.m_WasCanceled
		return m_WasCanceled



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void ClampPos(System.Int32& pos)
		System.String m_Text = this.m_Text
		System.Int32 m_stringLength = m_Text.m_stringLength

		if (constant1 > m_stringLength)
		    pos.m_value = m_stringLength
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Int32 get_caretPositionInternal()
		System.Int32 m_CaretPosition = this.m_CaretPosition
		ulong local2 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString.m_stringLength
		m_stringLength += m_CaretPosition
		return m_stringLength
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_caretPositionInternal(System.Int32 value)
		this.m_CaretPosition = value
		System.String m_Text = this.m_Text
		System.Int32 m_stringLength = m_Text.m_stringLength

		if (value > m_stringLength)
		    this.m_CaretPosition = m_stringLength
		    return
		    this.m_CaretPosition = 0
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Int32 get_caretSelectPositionInternal()
		System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition
		ulong local2 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString.m_stringLength
		m_stringLength += m_CaretSelectPosition
		return m_stringLength
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_caretSelectPositionInternal(System.Int32 value)
		this.m_CaretSelectPosition = value
		System.String m_Text = this.m_Text
		System.Int32 m_stringLength = m_Text.m_stringLength

		if (value > m_stringLength)
		    this.m_CaretSelectPosition = m_stringLength
		    return
		    this.m_CaretSelectPosition = 0
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Boolean get_hasSelection()
		ulong local2 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		ulong local5 = 0
		System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition

		System.String compositionString2 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString2.m_stringLength
		m_stringLength += m_CaretSelectPosition
		System.Boolean local9 = compositionString2 != m_stringLength
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnEnable()
		UnityEngine.Mesh mesh = new UnityEngine.Mesh()

		mesh..ctor()
		this._CaretMesh = mesh

		base.OnEnable()
		System.String m_Text = this.m_Text

		if (m_Text == 0)
		    System.String empty = System.String.Empty
		    this.m_Text = empty
		endif
        
		this.m_DrawStart = 0
		System.Int32 m_stringLength = m_Text.m_stringLength
		UnityEngine.UI.Text m_TextComponent = this.m_TextComponent
		this.m_DrawEnd = m_stringLength
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(m_TextComponent, local10) //(Object x, Object y)

		if (boolean == False)
            goto INSN_18286CD22
        endif
		UnityEngine.UI.Text m_TextComponent2 = this.m_TextComponent
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'MarkGeometryAsDirty' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_TextComponent2.RegisterDirtyVerticesCallback(unityAction) //(UnityAction action)
		UnityEngine.UI.Text m_TextComponent3 = this.m_TextComponent
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'UpdateLabel' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_TextComponent3.RegisterDirtyVerticesCallback(unityAction2) //(UnityAction action)

		this.UpdateLabel()

		INSN_18286CD22:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnDisable()

		this.DeactivateInputField()
		UnityEngine.UI.Text m_TextComponent = this.m_TextComponent
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(m_TextComponent, local5) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.UI.Text m_TextComponent2 = this.m_TextComponent
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'MarkGeometryAsDirty' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_TextComponent2.UnregisterDirtyVerticesCallback(unityAction) //(UnityAction action)
		    UnityEngine.UI.Text m_TextComponent3 = this.m_TextComponent
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'UpdateLabel' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_TextComponent3.UnregisterDirtyVerticesCallback(unityAction2) //(UnityAction action)
		endif
        

		UnityEngine.UI.CanvasUpdateRegistry.UnRegisterCanvasElementForRebuild(this) //(ICanvasElement element)
		UnityEngine.CanvasRenderer m_CachedInputRenderer = this.m_CachedInputRenderer

		System.Boolean boolean2 = UnityEngine.Object.op_Implicit(m_CachedInputRenderer) //(Object exists)

		if (boolean2 == False)
            goto INSN_18286C89C
        endif
		UnityEngine.CanvasRenderer m_CachedInputRenderer2 = this.m_CachedInputRenderer
		ulong local21 = 0

		m_CachedInputRenderer2.SetMesh(local21) //(Mesh mesh)

		INSN_18286C89C:

		base.OnDisable()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Collections.IEnumerator CaretBlink()
		Engine.Console.Unity.UIHelper.ConsoleInputField/<CaretBlink>d__85 enumeratorInstance = new Engine.Console.Unity.UIHelper.ConsoleInputField/<CaretBlink>d__85()
		ulong local3 = 0

		enumeratorInstance..ctor(local3) //(Int32 <>1__state)
		enumeratorInstance.<>4__this = this
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void SetCaretVisible()

		if (this.m_AllowInput != False)
		    this.m_CaretVisible = True
		    ulong local1 = 0

		    System.Single unscaledTime = UnityEngine.Time.unscaledTime
		    this.m_BlinkStartTime = unscaledTime

		    this.SetCaretActive()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void SetCaretActive()

		if (this.m_AllowInput != False)
		    System.Single m_CaretBlinkRate = this.m_CaretBlinkRate
		    ulong local2 = 0

		    if (m_CaretBlinkRate <= local2)
		        this.m_CaretVisible = True
		        return
		    endif
            

		    if (this.m_BlinkCoroutine != 0)
                goto INSN_18286D87C
            endif
		    Engine.Console.Unity.UIHelper.ConsoleInputField/<CaretBlink>d__85 enumeratorInstance = new Engine.Console.Unity.UIHelper.ConsoleInputField/<CaretBlink>d__85()
		    ulong local5 = 0

		    enumeratorInstance..ctor(local5) //(Int32 <>1__state)
		    enumeratorInstance.<>4__this = this

		    UnityEngine.Coroutine coroutine = base.StartCoroutine(enumeratorInstance) //(IEnumerator routine)
		    this.m_BlinkCoroutine = coroutine

		    INSN_18286D87C:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnFocus()
		System.String m_Text = this.m_Text
		System.Int32 m_stringLength = m_Text.m_stringLength
		ulong local3 = 0
		this.m_CaretPosition = m_stringLength
		System.Int32 m_stringLength2 = m_Text.m_stringLength

		if (m_stringLength > m_stringLength2)
		    this.m_CaretPosition = m_stringLength2
		    this.m_CaretPosition = local3
		endif
        
		this.m_CaretSelectPosition = local3
		System.Int32 m_stringLength3 = m_Text.m_stringLength
		this.m_CaretSelectPosition = m_stringLength3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void SelectAll()
		System.String m_Text = this.m_Text
		System.Int32 m_stringLength = m_Text.m_stringLength
		ulong local3 = 0
		this.m_CaretPosition = m_stringLength
		System.Int32 m_stringLength2 = m_Text.m_stringLength

		if (m_stringLength > m_stringLength2)
		    this.m_CaretPosition = m_stringLength2
		    this.m_CaretPosition = local3
		endif
        
		this.m_CaretSelectPosition = local3
		System.Int32 m_stringLength3 = m_Text.m_stringLength
		this.m_CaretSelectPosition = m_stringLength3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void MoveTextEnd(System.Boolean shift)
		System.String m_Text = this.m_Text
		System.Int32 m_stringLength = m_Text.m_stringLength

		if (shift == False)
		    this.m_CaretPosition = m_stringLength
		    System.Int32 m_stringLength2 = m_Text.m_stringLength

		    if (m_stringLength > m_stringLength2)
		        this.m_CaretPosition = m_stringLength2
		        m_stringLength = m_stringLength2
		        m_stringLength2. = 0
		    endif
            
		    ulong local6 = 0

		    System.String compositionString = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength3 = compositionString.m_stringLength
		    m_stringLength3 += m_stringLength
		    this.m_CaretSelectPosition = m_stringLength3
		    System.String m_Text2 = this.m_Text
		    System.Int32 m_stringLength4 = m_Text2.m_stringLength
		    this.m_CaretSelectPosition = 0
		else
		    this.m_CaretSelectPosition = m_stringLength
		    System.Int32 m_stringLength5 = m_Text.m_stringLength

		    if (m_stringLength > m_stringLength5)
		        this.m_CaretSelectPosition = m_stringLength5
		        m_stringLength5. = 0
		    endif
            

		    this.UpdateLabel()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void MoveTextStart(System.Boolean shift)
		System.String m_Text = this.m_Text

		if (shift == False)
		    this.m_CaretPosition = 0
		    System.Int32 m_stringLength = m_Text.m_stringLength
		    this.m_CaretPosition = m_stringLength
		    ulong local5 = 0

		    System.String compositionString = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength2 = compositionString.m_stringLength
		    m_stringLength2 += m_stringLength
		    this.m_CaretSelectPosition = m_stringLength2
		    System.String m_Text2 = this.m_Text
		    System.Int32 m_stringLength3 = m_Text2.m_stringLength

		    if (m_stringLength2 <= m_stringLength3)
                goto INSN_18286C66C
            endif
		    this.m_CaretSelectPosition = 0
		else
		    this.m_CaretSelectPosition = 0
		    System.Int32 m_stringLength4 = m_Text.m_stringLength
		    this.m_CaretSelectPosition = m_stringLength4
		endif
        

		this.UpdateLabel()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	static System.String get_clipboard()
		UnityEngine.TextEditor textEditor = new UnityEngine.TextEditor()

		textEditor..ctor()

		System.Boolean boolean = textEditor.Paste()

		System.String text = textEditor.text
		return text
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	static System.Void set_clipboard(System.String value)
		UnityEngine.TextEditor textEditor = new UnityEngine.TextEditor()

		textEditor..ctor()

		textEditor.text = value

		textEditor.OnFocus()

		textEditor.Copy()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void LateUpdate()

		if (this.m_ShouldActivateNextUpdate != False)

		    if (this.m_AllowInput != False)
		        this.m_ShouldActivateNextUpdate = False
		        return
		    endif
            

		    this.ActivateInputFieldInternal()
		    this.m_ShouldActivateNextUpdate = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	UnityEngine.Vector2 ScreenToLocal(UnityEngine.Vector2 screen)
		UnityEngine.UI.Text m_TextComponent = this.m_TextComponent

		UnityEngine.Canvas canvas = m_TextComponent.canvas
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(canvas, local7) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		    UnityEngine.RenderMode renderMode = canvas.renderMode

		    if (renderMode != 0)

		        UnityEngine.Camera worldCamera = canvas.worldCamera
		        ulong local16 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(worldCamera, local16) //(Object x, Object y)

		        if (boolean2 == False)
                    goto INSN_18286D67C
                endif

		        UnityEngine.Camera worldCamera2 = canvas.worldCamera

		        UnityEngine.Ray ray = canvas.ScreenPointToRay()
		        UnityEngine.UI.Text m_TextComponent2 = this.m_TextComponent

		        UnityEngine.Transform transform = m_TextComponent2.transform

		        UnityEngine.Vector3 forward = m_TextComponent2.forward
		        UnityEngine.UI.Text m_TextComponent3 = this.m_TextComponent

		        UnityEngine.Transform transform2 = m_TextComponent3.transform

		        UnityEngine.Vector3 position = m_TextComponent3.position

		        m_TextComponent3..ctor()

		        System.Boolean boolean3 = m_TextComponent3.Raycast()
		        UnityEngine.UI.Text m_TextComponent4 = this.m_TextComponent
		        ulong local38 = 0

		        UnityEngine.Transform transform3 = m_TextComponent4.transform

		        UnityEngine.Vector3 point = m_TextComponent4.GetPoint(local38) //(Single distance)
		    else
		        UnityEngine.UI.Text m_TextComponent5 = this.m_TextComponent

		        UnityEngine.Transform transform4 = m_TextComponent5.transform
		    endif
            

		    UnityEngine.Vector3 vector3 = m_TextComponent5.InverseTransformPoint()

		    INSN_18286D67C:
		    return vector3
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Int32 GetUnclampedCharacterLineFromPosition(UnityEngine.Vector2 pos, UnityEngine.TextGenerator generator)
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Int32 GetCharacterIndexFromPosition(UnityEngine.Vector2 pos)
		UnityEngine.UI.Text m_TextComponent = this.m_TextComponent

		UnityEngine.TextGenerator cachedTextGenerator = m_TextComponent.cachedTextGenerator

		System.Int32 lineCount = cachedTextGenerator.lineCount

		if (lineCount != 0)

		    System.Int32 lineCount2 = cachedTextGenerator.lineCount

		    if (lineCount2 > 0)

		        System.Collections.Generic.IList`1<UnityEngine.UILineInfo> lines = cachedTextGenerator.lines
		        ulong local11 = 0
		        ulong local14 = 0

		        System.Int32 lineEndPosition = Engine.Console.Unity.UIHelper.ConsoleInputField.GetLineEndPosition(cachedTextGenerator, local14) //(TextGenerator gen, Int32 line)

		        if (local12 < lineEndPosition)

		            System.Int32 characterCountVisible = cachedTextGenerator.characterCountVisible

		            if (local12 < characterCountVisible)

		                System.Collections.Generic.IList`1<UnityEngine.UICharInfo> characters = cachedTextGenerator.characters
		                  = characters.
		                UnityEngine.UI.Text m_TextComponent2 = this.m_TextComponent

		                System.Single pixelsPerUnit = m_TextComponent2.pixelsPerUnit
		                UnityEngine.UI.Text m_TextComponent3 = this.m_TextComponent

		                System.Single pixelsPerUnit2 = m_TextComponent3.pixelsPerUnit

		                if (local21 > pos)
                            goto INSN_18286AEC7
                        endif
		                local12 += 1
		            endif
                    
		            return lineEndPosition

		            INSN_18286AEC7:
		        endif
                

		        System.Int32 characterCountVisible2 = cachedTextGenerator.characterCountVisible
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Boolean MayDrag(UnityEngine.EventSystems.PointerEventData eventData)

		System.Boolean isActive = this.IsActive()

		if (isActive != False)

		    System.Boolean isInteractable = this.IsInteractable()

		    if (isInteractable != False)

		        if (eventData.<button>k__BackingField == 0)
		            UnityEngine.UI.Text m_TextComponent = this.m_TextComponent
		            ulong local6 = 0

		            System.Boolean boolean = UnityEngine.Object.op_Inequality(m_TextComponent, local6) //(Object x, Object y)
		            return boolean
		        endif
                
		        ulong local8 = 0
		        return local8
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnBeginDrag(UnityEngine.EventSystems.PointerEventData eventData)

		System.Boolean boolean = this.MayDrag(eventData) //(PointerEventData eventData)

		if (boolean != False)
		    this.m_UpdateDrag = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnDrag(UnityEngine.EventSystems.PointerEventData eventData)
		ulong local2 = 0

		System.Boolean boolean = this.MayDrag(eventData) //(PointerEventData eventData)

		if (boolean != False)
		    UnityEngine.UI.Text m_TextComponent = this.m_TextComponent

		    UnityEngine.RectTransform rectTransform = m_TextComponent.rectTransform
		    UnityEngine.Vector2 position = eventData.<position>k__BackingField
		    System.Single single = eventData.<position>k__BackingField.y

		    UnityEngine.Camera pressEventCamera = eventData.pressEventCamera

		    System.Boolean boolean2 = UnityEngine.RectTransformUtility.ScreenPointToLocalPointInRectangle(rectTransform, position, pressEventCamera, local2) //(RectTransform rect, Vector2 screenPoint, Camera cam, Vector2& localPoint)

		    System.Int32 characterIndexFromPosition = this.GetCharacterIndexFromPosition(local2) //(Vector2 pos)
		    System.Int32 m_DrawStart = this.m_DrawStart
		    m_DrawStart += characterIndexFromPosition
		    this.m_CaretSelectPosition = m_DrawStart
		    System.String m_Text = this.m_Text
		    System.Int32 m_stringLength = m_Text.m_stringLength

		    if (m_DrawStart > m_stringLength)
		        this.m_CaretSelectPosition = m_stringLength
		        this.m_CaretSelectPosition = local2
		    endif
            

		    UnityEngine.UI.CanvasUpdateRegistry.RegisterCanvasElementForGraphicRebuild(this) //(ICanvasElement element)
		    UnityEngine.UI.Text m_TextComponent2 = this.m_TextComponent

		    UnityEngine.RectTransform rectTransform2 = m_TextComponent2.rectTransform
		    ulong local23 = 0

		    UnityEngine.Camera pressEventCamera2 = eventData.pressEventCamera

		    System.Boolean boolean3 = UnityEngine.RectTransformUtility.RectangleContainsScreenPoint(rectTransform2, local23, pressEventCamera2) //(RectTransform rect, Vector2 screenPoint, Camera cam)
		    System.Boolean local28 = boolean3 == False
		    this.m_DragPositionOutOfBounds = local28

		    if (boolean3 != False)
                goto INSN_18286CB3A
            endif

		    if (this.m_DragCoroutine != local2)
                goto INSN_18286CB3A
            endif
		    Engine.Console.Unity.UIHelper.ConsoleInputField/<MouseDragOutsideRect>d__102 enumeratorInstance = new Engine.Console.Unity.UIHelper.ConsoleInputField/<MouseDragOutsideRect>d__102()
		    ulong local31 = 0

		    enumeratorInstance..ctor(local31) //(Int32 <>1__state)
		    enumeratorInstance.<>4__this = this
		    enumeratorInstance.eventData = eventData

		    UnityEngine.Coroutine coroutine = base.StartCoroutine(enumeratorInstance) //(IEnumerator routine)
		    this.m_DragCoroutine = coroutine

		    INSN_18286CB3A:

		    eventData.Use()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Collections.IEnumerator MouseDragOutsideRect(UnityEngine.EventSystems.PointerEventData eventData)
		Engine.Console.Unity.UIHelper.ConsoleInputField/<MouseDragOutsideRect>d__102 enumeratorInstance = new Engine.Console.Unity.UIHelper.ConsoleInputField/<MouseDragOutsideRect>d__102()
		ulong local4 = 0

		enumeratorInstance..ctor(local4) //(Int32 <>1__state)
		enumeratorInstance.<>4__this = this
		enumeratorInstance.eventData = eventData
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnEndDrag(UnityEngine.EventSystems.PointerEventData eventData)

		System.Boolean boolean = this.MayDrag(eventData) //(PointerEventData eventData)

		if (boolean != False)
		    this.m_UpdateDrag = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnPointerDown(UnityEngine.EventSystems.PointerEventData eventData)

		System.Boolean boolean = this.MayDrag(eventData) //(PointerEventData eventData)

		if (boolean != False)
		    ulong local4 = 0

		    UnityEngine.EventSystems.EventSystem current = UnityEngine.EventSystems.EventSystem.current

		    UnityEngine.GameObject gameObject = base.gameObject

		    current.SetSelectedGameObject(gameObject, eventData) //(GameObject selected, BaseEventData pointer)
		    System.Boolean m_AllowInput = this.m_AllowInput

		    base.OnPointerDown(eventData) //(PointerEventData eventData)

		    if (m_AllowInput != False)

		        UnityEngine.Vector2 vector2 = this.ScreenToLocal()

		        System.Int32 characterIndexFromPosition = this.GetCharacterIndexFromPosition(vector2) //(Vector2 pos)
		        System.Int32 m_DrawStart = this.m_DrawStart
		        ulong local18 = 0
		        m_DrawStart += characterIndexFromPosition
		        this.m_CaretPosition = m_DrawStart
		        System.String m_Text = this.m_Text
		        System.Int32 m_stringLength = m_Text.m_stringLength

		        if (m_DrawStart > m_stringLength)
		            this.m_CaretPosition = m_stringLength
		            this.m_CaretPosition = local18
		        endif
                
		        this.m_CaretSelectPosition = m_DrawStart
		        System.String m_Text2 = this.m_Text
		        System.Int32 m_stringLength2 = m_Text2.m_stringLength

		        if (m_DrawStart <= m_stringLength2)
                    goto INSN_18286D205
                endif
		        this.m_CaretSelectPosition = m_stringLength2
		        this.m_CaretSelectPosition = local18
		    endif
            

		    this.UpdateLabel()

		    eventData.Use()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	Engine.Console.Unity.UIHelper.ConsoleInputField/EditState KeyPressed(UnityEngine.Event evt)

		UnityEngine.EventModifiers modifiers = evt.modifiers
		ulong local4 = 0
		System.Int32 local5 = modifiers.value__

		UnityEngine.RuntimePlatform platform = UnityEngine.Application.platform

		if (platform != 0)

		    if (platform != 1)
		    else
		    endif
            
		    System.Int64 local7 = 0

		    if (local7 == 0)
                goto INSN_18286B60B
            endif

		    if (local5 > 4)
                goto INSN_18286B60B
            endif

		    INSN_18286B60B:

		    UnityEngine.KeyCode keyCode = evt.keyCode

		    if (keyCode <= 99)
                goto INSN_18286B97B
            endif

		    if (keyCode <= 120)
                goto INSN_18286B87D
            endif

		    if (keyCode != 127)
                goto INSN_18286B766
            endif
		    ulong local11 = 0

		    System.String compositionString = UnityEngine.Input.compositionString
		    ulong local14 = 0
		    System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition

		    System.String compositionString2 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength = compositionString2.m_stringLength
		    m_stringLength += m_CaretSelectPosition

		    if (compositionString2 != m_stringLength)
                goto INSN_18286B6F4
            endif
		    System.Int32 m_CaretPosition = this.m_CaretPosition
		    ulong local19 = 0

		    System.String compositionString3 = UnityEngine.Input.compositionString
		    System.String m_Text = this.m_Text
		    System.Int32 m_stringLength2 = compositionString3.m_stringLength
		    m_stringLength2 += m_CaretPosition

		    if (m_stringLength2 >= m_Text.m_stringLength)
                goto INSN_18286B743
            endif
		    System.Int32 m_CaretPosition2 = this.m_CaretPosition
		    ulong local24 = 0

		    System.String compositionString4 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength3 = compositionString4.m_stringLength
		    m_stringLength3 += m_CaretPosition2
		    System.Int32 1 = 1

		    System.String string = m_Text.Remove(m_stringLength3, 1) //(Int32 startIndex, Int32 count)
		    this.m_Text = string

		    INSN_18286B6F4:

		    this.Delete()
		    Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent m_OnValueChange = this.m_OnValueChange

		    if (m_OnValueChange == 0)
                goto INSN_18286B739
            endif
		    System.String m_Text2 = this.m_Text

		    m_OnValueChange.Invoke(m_Text2) //(T0 arg0)

		    INSN_18286B739:

		    this.UpdateLabel()

		    INSN_18286B743:
		    ulong local33 = 0
		    return local33

		    INSN_18286B766:
		    System.Int32 -275 = 4294967021

		    if (-275 == 0)
                goto INSN_18286B865
            endif

		    if (-275 == 0)
                goto INSN_18286B84D
            endif

		    if (-275 == 0)
                goto INSN_18286BA58
            endif

		    if (-275 == 0)
                goto INSN_18286B7A5
            endif

		    if (-275 != 1)
                goto INSN_18286BA58
            endif

		    this.MoveTextEnd()

		    INSN_18286B7A5:
		    System.String m_Text3 = this.m_Text

		    if (constant27 != 0)
                goto INSN_18286B81F
            endif
		    this.m_CaretPosition = 0
		    System.Int32 m_stringLength4 = m_Text3.m_stringLength
		    this.m_CaretPosition = m_stringLength4
		    ulong local37 = 0

		    System.String compositionString5 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength5 = compositionString5.m_stringLength
		    m_stringLength5 += m_stringLength4
		    this.m_CaretSelectPosition = m_stringLength5
		    System.String m_Text4 = this.m_Text
		    System.Int32 m_stringLength6 = m_Text4.m_stringLength

		    if (m_stringLength5 <= m_stringLength6)
                goto INSN_18286B739
            endif
		    this.m_CaretSelectPosition = 0

		    INSN_18286B81F:
		    this.m_CaretSelectPosition = 0
		    System.Int32 m_stringLength7 = m_Text4.m_stringLength
		    this.m_CaretSelectPosition = m_stringLength7

		    INSN_18286B84D:

		    this.MoveLeft()

		    INSN_18286B865:

		    this.MoveRight()

		    INSN_18286B87D:

		    if (m_Text4 != 118)
                goto INSN_18286B91B
            endif

		    if (m_stringLength4 == 0)
                goto INSN_18286BA58
            endif
		    UnityEngine.TextEditor textEditor = new UnityEngine.TextEditor()

		    textEditor..ctor()

		    System.Boolean boolean = textEditor.Paste()

		    System.String text = textEditor.text

		    this.Append(text) //(String input)

		    INSN_18286B91B:

		    if (text != 120)
                goto INSN_18286BA58
            endif

		    if (textEditor == 0)
                goto INSN_18286BA58
            endif

		    System.String selectedString = this.GetSelectedString()

		    Engine.Console.Unity.UIHelper.ConsoleInputField.clipboard = selectedString

		    this.Delete()

		    this.SendOnValueChangedAndUpdateLabel()

		    INSN_18286B97B:

		    if (selectedString != 8)
                goto INSN_18286B994
            endif

		    this.Backspace()

		    INSN_18286B994:

		    if (selectedString != 97)
                goto INSN_18286BA14
            endif

		    if (selectedString == 0)
                goto INSN_18286BA58
            endif
		    System.String m_Text5 = this.m_Text
		    System.Int32 m_stringLength8 = m_Text5.m_stringLength
		    this.m_CaretPosition = m_stringLength8
		    System.Int32 m_stringLength9 = m_Text5.m_stringLength

		    if (m_stringLength8 <= m_stringLength9)
                goto INSN_18286B9E6
            endif
		    this.m_CaretPosition = m_stringLength9
		    this.m_CaretPosition = 0

		    INSN_18286B9E6:
		    this.m_CaretSelectPosition = 0
		    System.Int32 m_stringLength10 = m_Text5.m_stringLength
		    this.m_CaretSelectPosition = m_stringLength10

		    INSN_18286BA14:

		    if (m_Text5 != 99)
                goto INSN_18286BA58
            endif

		    if (selectedString == 0)
                goto INSN_18286BA58
            endif

		    System.String selectedString2 = this.GetSelectedString()

		    Engine.Console.Unity.UIHelper.ConsoleInputField.clipboard = selectedString2

		    INSN_18286BA58:

		    System.Char character = m_CaretPosition.character

		    if (character == constant82)
                goto INSN_18286B743
            endif

		    System.Char character2 = m_CaretPosition.character

		    if (character2 == constant83)
                goto INSN_18286BA85
            endif

		    if (character2 != constant84)
                goto INSN_18286BA8A
            endif

		    INSN_18286BA85:
		    System.Int64 local68 = 10

		    INSN_18286BA8A:

		    if (constant31 != 0)
                goto INSN_18286B743
            endif

		    if (local68 == 127)
                goto INSN_18286B743
            endif
		      = selectedString2.

		    System.Boolean boolean2 = .Contains(local68) //(T item)

		    if (boolean2 != False)
                goto INSN_18286BB2F
            endif

		    if (boolean2 <= True)
                goto INSN_18286BB19
            endif
		      = selectedString2.

		    UnityEngine.Font font = .font

		    System.Boolean boolean3 = font.HasCharacter(local68) //(Char c)

		    if (boolean3 == False)
                goto INSN_18286BB2F
            endif

		    INSN_18286BB19:

		    [instruction error - managed method being called is null]

		    INSN_18286BB2F:

		    if (local68 != 0)
                goto INSN_18286B743
            endif
		    ulong local74 = 0

		    System.String compositionString6 = UnityEngine.Input.compositionString

		    if (compositionString6.m_stringLength <= 0)
                goto INSN_18286B743
            endif
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Boolean IsValidChar(System.Char c)

		if (c != constant4)
		    System.Collections.Generic.List`1<System.Char> blockedChars = this.BlockedChars

		    System.Boolean boolean = blockedChars.Contains(c) //(T item)

		    if (boolean == False)

		        if (boolean > True)
		            UnityEngine.UI.Text m_TextComponent = this.m_TextComponent

		            UnityEngine.Font font = m_TextComponent.font

		            System.Boolean boolean2 = font.HasCharacter(c) //(Char c)
		            return boolean2
		        endif
                
		        return True
		    endif
            
		    ulong local9 = 0
		    return local9
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void ProcessEvent(UnityEngine.Event e)

		Engine.Console.Unity.UIHelper.ConsoleInputField/EditState editState = this.KeyPressed(e) //(Event evt)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnUpdateSelected(UnityEngine.EventSystems.BaseEventData eventData)

		if (this.m_AllowInput != False)
		    ulong local2 = 0
		    UnityEngine.Event m_ProcessingEvent = this.m_ProcessingEvent

		    System.Boolean boolean = UnityEngine.Event.PopEvent(m_ProcessingEvent) //(Event outEvent)

		    if (boolean != False)
		        UnityEngine.Event m_ProcessingEvent2 = this.m_ProcessingEvent

		        UnityEngine.EventType rawType = m_ProcessingEvent2.rawType

		        if (rawType == 4)
		            UnityEngine.Event m_ProcessingEvent3 = this.m_ProcessingEvent

		            Engine.Console.Unity.UIHelper.ConsoleInputField/EditState editState = this.KeyPressed(m_ProcessingEvent3) //(Event evt)

		            if (editState == 1)

		                this.DeactivateInputField()
		            else

		                if (local2 != 0)
		                endif
                        

		                this.UpdateLabel()
		            endif
                    

		            eventData.Use()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.String GetSelectedString()
		ulong local2 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		ulong local5 = 0
		System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition

		System.String compositionString2 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString2.m_stringLength
		m_stringLength += m_CaretSelectPosition

		if (compositionString2 != m_stringLength)
		    System.Int32 m_CaretPosition = this.m_CaretPosition
		    ulong local10 = 0

		    System.String compositionString3 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength2 = compositionString3.m_stringLength
		    ulong local13 = 0
		    m_stringLength2 += m_CaretPosition
		    System.Int32 m_CaretSelectPosition2 = this.m_CaretSelectPosition

		    System.String compositionString4 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength3 = compositionString4.m_stringLength
		    m_CaretSelectPosition2 += m_stringLength3
		    if (m_stringLength2 <= m_CaretSelectPosition2) m_stringLength2 = m_CaretSelectPosition2
		    System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		    stringBuilder..ctor()
		    if (m_stringLength2 <= m_CaretSelectPosition2) m_CaretSelectPosition2 = m_stringLength2

		    if (m_CaretSelectPosition2 < m_stringLength2)
		        System.String m_Text = this.m_Text

		        System.Char chars = m_Text.Chars

		        System.Text.StringBuilder stringBuilder2 = stringBuilder.Append(chars) //(Char value)
		        m_CaretSelectPosition2 += 1
		    endif
            

		    System.String string = stringBuilder.ToString()
		    return string
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Int32 FindtNextWordBegin()
		System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition
		ulong local2 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		System.String m_Text = this.m_Text
		System.Int32 m_stringLength = compositionString.m_stringLength
		System.Int32 local6 = m_CaretSelectPosition + 1
		System.Int32 m_stringLength2 = m_Text.m_stringLength
		local6 += m_stringLength

		if (local6 < m_stringLength2)
		    ulong local8 = 0
		    System.Int32 m_CaretSelectPosition2 = this.m_CaretSelectPosition
		    System.Char[] kSeparators = Engine.Console.Unity.UIHelper.ConsoleInputField.kSeparators

		    System.String compositionString2 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength3 = compositionString2.m_stringLength
		    System.Int32 local13 = m_CaretSelectPosition2 + 1
		    local13 += m_stringLength3

		    System.Int32 int32 = m_Text.IndexOfAny(kSeparators, local13) //(Char[] anyOf, Int32 startIndex)

		    if (int32 != -1)
		        int32 += 1
		        return int32
		    endif
            
		    System.String m_Text2 = this.m_Text
		endif
        
		m_stringLength = m_stringLength2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void MoveRight(System.Boolean shift, System.Boolean ctrl)
		ulong local4 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		ulong local7 = 0
		System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition

		System.String compositionString2 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString2.m_stringLength
		m_stringLength += m_CaretSelectPosition

		if (compositionString2 != m_stringLength)

		    if (shift == False)
		        ulong local12 = 0

		        System.String compositionString3 = UnityEngine.Input.compositionString
		        ulong local15 = 0
		        System.Int32 m_CaretSelectPosition2 = this.m_CaretSelectPosition

		        System.String compositionString4 = UnityEngine.Input.compositionString
		        System.Int32 m_stringLength2 = compositionString4.m_stringLength
		        m_stringLength2 += m_CaretSelectPosition2

		        System.Int32 int32 = UnityEngine.Mathf.Max(local15, m_stringLength2) //(Int32 a, Int32 b)
		        ulong local21 = 0
		        this.m_CaretSelectPosition = int32
		        m_stringLength2 = int32
		        System.String m_Text = this.m_Text
		        System.Int32 m_stringLength3 = m_Text.m_stringLength

		        if (m_stringLength2 > m_stringLength3)
		            this.m_CaretSelectPosition = m_stringLength3
		            this.m_CaretSelectPosition = local21
		        endif
                
		        this.m_CaretPosition = m_stringLength2
		        System.String m_Text2 = this.m_Text
		        System.Int32 m_stringLength4 = m_Text2.m_stringLength

		        if (m_stringLength2 <= m_stringLength4)
                    goto INSN_18286C4B5
                endif
		        this.m_CaretPosition = m_stringLength4
		    else

		        if (ctrl == False)
		            System.Int32 m_CaretSelectPosition3 = this.m_CaretSelectPosition
		            ulong local27 = 0

		            System.String compositionString5 = UnityEngine.Input.compositionString
		            System.Int32 m_stringLength5 = compositionString5.m_stringLength
		            System.Int32 local30 = m_CaretSelectPosition3 + 1
		            local30 += m_stringLength5
		        else
		            System.Int32 m_CaretSelectPosition4 = this.m_CaretSelectPosition
		            ulong local32 = 0

		            System.String compositionString6 = UnityEngine.Input.compositionString
		            System.String m_Text3 = this.m_Text
		            System.Int32 m_stringLength6 = compositionString6.m_stringLength
		            System.Int32 local36 = m_CaretSelectPosition4 + 1
		            System.Int32 m_stringLength7 = m_Text3.m_stringLength
		            local36 += m_stringLength6

		            if (local36 < m_stringLength7)
		                ulong local38 = 0
		                System.Int32 m_CaretSelectPosition5 = this.m_CaretSelectPosition
		                System.Char[] kSeparators = Engine.Console.Unity.UIHelper.ConsoleInputField.kSeparators

		                System.String compositionString7 = UnityEngine.Input.compositionString
		                System.Int32 m_stringLength8 = compositionString7.m_stringLength
		                System.Int32 local43 = m_CaretSelectPosition5 + 1
		                local43 += m_stringLength8

		                System.Int32 int322 = m_Text3.IndexOfAny(kSeparators, local43) //(Char[] anyOf, Int32 startIndex)

		                if (int322 != -1)
		                    int322 += 1
		                else
		                    System.String m_Text4 = this.m_Text
		                else
		                endif
                        

		                if (shift != False)
                            goto INSN_18286C4CE
                        endif
		                ulong local48 = 0
		                this.m_CaretPosition = m_stringLength7
		                System.String m_Text5 = this.m_Text
		                System.Int32 m_stringLength9 = m_Text5.m_stringLength

		                if (m_stringLength7 <= m_stringLength9)
                            goto INSN_18286C48D
                        endif
		                this.m_CaretPosition = m_stringLength9
		                this.m_CaretPosition = local48

		                INSN_18286C48D:
		                this.m_CaretSelectPosition = m_stringLength7
		                System.String m_Text6 = this.m_Text
		                System.Int32 m_stringLength10 = m_Text6.m_stringLength

		                if (m_stringLength7 <= m_stringLength10)
                            goto INSN_18286C4B5
                        endif
		                this.m_CaretSelectPosition = m_stringLength10
		            endif
                    
		            return

		            INSN_18286C4CE:
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Int32 FindtPrevWordBegin()
		ulong local2 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString.m_stringLength
		local2 += m_stringLength
		System.String m_Text = this.m_Text
		ulong local6 = 0
		System.Char[] kSeparators = Engine.Console.Unity.UIHelper.ConsoleInputField.kSeparators

		System.String compositionString2 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength2 = compositionString2.m_stringLength
		 += m_stringLength2

		System.Int32 int32 = m_Text.LastIndexOfAny(kSeparators, null) //(Char[] anyOf, Int32 startIndex)

		if (int32 != -1)
		    int32 += 1
		    return int32
		endif
        
		ulong local13 = 0
		return local13
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void MoveLeft(System.Boolean shift, System.Boolean ctrl)
		ulong local4 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		ulong local7 = 0
		System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition

		System.String compositionString2 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString2.m_stringLength
		m_stringLength += m_CaretSelectPosition

		if (compositionString2 != m_stringLength)

		    if (shift == False)
		        ulong local12 = 0

		        System.String compositionString3 = UnityEngine.Input.compositionString
		        ulong local15 = 0
		        System.Int32 m_CaretSelectPosition2 = this.m_CaretSelectPosition

		        System.String compositionString4 = UnityEngine.Input.compositionString
		        System.Int32 m_stringLength2 = compositionString4.m_stringLength
		        m_stringLength2 += m_CaretSelectPosition2

		        System.Int32 int32 = UnityEngine.Mathf.Min(local15, m_stringLength2) //(Int32 a, Int32 b)
		        ulong local21 = 0
		        this.m_CaretSelectPosition = int32
		        m_stringLength2 = int32
		        System.String m_Text = this.m_Text
		        System.Int32 m_stringLength3 = m_Text.m_stringLength

		        if (m_stringLength2 > m_stringLength3)
		            this.m_CaretSelectPosition = m_stringLength3
		            this.m_CaretSelectPosition = local21
		        endif
                
		        this.m_CaretPosition = m_stringLength2
		        System.String m_Text2 = this.m_Text
		        System.Int32 m_stringLength4 = m_Text2.m_stringLength

		        if (m_stringLength2 <= m_stringLength4)
                    goto INSN_18286C14C
                endif
		        this.m_CaretPosition = m_stringLength4

		        INSN_18286C14C:
		        return
		    endif
            

		    if (ctrl != False)
                goto INSN_18286C189
            endif
		    System.Int32 m_CaretSelectPosition3 = this.m_CaretSelectPosition
		    ulong local27 = 0

		    System.String compositionString5 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength5 = compositionString5.m_stringLength
		    m_stringLength5 += m_CaretSelectPosition3

		    INSN_18286C189:

		    System.Int32 int322 = this.FindtPrevWordBegin()

		    if (shift != False)
                goto INSN_18286C1FE
            endif
		    ulong local32 = 0
		    this.m_CaretPosition = int322
		    System.String m_Text3 = this.m_Text
		    System.Int32 m_stringLength6 = m_Text3.m_stringLength

		    if (int322 <= m_stringLength6)
                goto INSN_18286C1CD
            endif
		    this.m_CaretPosition = m_stringLength6
		    this.m_CaretPosition = local32

		    INSN_18286C1CD:
		    this.m_CaretSelectPosition = int322
		    System.String m_Text4 = this.m_Text
		    System.Int32 m_stringLength7 = m_Text4.m_stringLength

		    if (int322 <= m_stringLength7)
                goto INSN_18286C14C
            endif
		    this.m_CaretSelectPosition = m_stringLength7

		    INSN_18286C1FE:
		    this.m_CaretSelectPosition = int322
		    ulong local37 = 0
		    this.m_CaretSelectPosition = local37
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Int32 DetermineCharacterLine(System.Int32 charPos, UnityEngine.TextGenerator generator)
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Int32 LineUpCharacterPosition(System.Int32 originalPos, System.Boolean goToFirstChar)

		UnityEngine.TextGenerator cachedInputTextGenerator = this.cachedInputTextGenerator

		System.Int32 characterCountVisible = cachedInputTextGenerator.characterCountVisible

		if (originalPos < characterCountVisible)

		    UnityEngine.TextGenerator cachedInputTextGenerator2 = this.cachedInputTextGenerator

		    System.Collections.Generic.IList`1<UnityEngine.UICharInfo> characters = cachedInputTextGenerator2.characters

		    UnityEngine.TextGenerator cachedInputTextGenerator3 = this.cachedInputTextGenerator
		    ulong local14 = 0
		    return local14
		endif
        
		ulong local15 = 0
		return local15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Int32 LineDownCharacterPosition(System.Int32 originalPos, System.Boolean goToLastChar)

		UnityEngine.TextGenerator cachedInputTextGenerator = this.cachedInputTextGenerator

		System.Int32 characterCountVisible = cachedInputTextGenerator.characterCountVisible

		if (originalPos < characterCountVisible)

		    UnityEngine.TextGenerator cachedInputTextGenerator2 = this.cachedInputTextGenerator

		    System.Collections.Generic.IList`1<UnityEngine.UICharInfo> characters = cachedInputTextGenerator2.characters

		    UnityEngine.TextGenerator cachedInputTextGenerator3 = this.cachedInputTextGenerator

		    UnityEngine.TextGenerator cachedInputTextGenerator4 = this.cachedInputTextGenerator

		    System.Int32 lineCount = cachedInputTextGenerator4.lineCount

		    if (lineCount > 1)

		        UnityEngine.TextGenerator cachedInputTextGenerator5 = this.cachedInputTextGenerator
		        System.Int32 1 = 1

		        System.Int32 lineEndPosition = Engine.Console.Unity.UIHelper.ConsoleInputField.GetLineEndPosition(cachedInputTextGenerator5, 1) //(TextGenerator gen, Int32 line)

		        UnityEngine.TextGenerator cachedInputTextGenerator6 = this.cachedInputTextGenerator

		        System.Collections.Generic.IList`1<UnityEngine.UILineInfo> lines = cachedInputTextGenerator6.lines

		        if (constant23 < lineEndPosition)

		            UnityEngine.TextGenerator cachedInputTextGenerator7 = this.cachedInputTextGenerator

		            System.Collections.Generic.IList`1<UnityEngine.UICharInfo> characters2 = cachedInputTextGenerator7.characters

		            if ( >= constant24)
                        goto INSN_18286BD83
                    endif
		             += 1
		        endif
                
		        return lineEndPosition
		    endif
            

		    if (goToLastChar != False)
                goto INSN_18286BD87
            endif

		    INSN_18286BD83:
		    lineCount = originalPos
		endif
        
		System.String m_Text = this.m_Text
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void Delete()
		System.Int32 m_CaretPosition = this.m_CaretPosition
		ulong local2 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString.m_stringLength
		ulong local5 = 0
		System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition

		System.String compositionString2 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength2 = compositionString2.m_stringLength
		m_stringLength2 += m_CaretSelectPosition

		if (compositionString2 != m_stringLength2)
		    ulong local10 = 0

		    System.String compositionString3 = UnityEngine.Input.compositionString
		    ulong local13 = 0
		    System.Int32 m_CaretSelectPosition2 = this.m_CaretSelectPosition

		    System.String compositionString4 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength3 = compositionString4.m_stringLength
		    m_stringLength3 += m_CaretSelectPosition2
		    System.Int32 m_CaretSelectPosition3 = this.m_CaretSelectPosition
		    ulong local18 = 0

		    System.String compositionString5 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength4 = compositionString5.m_stringLength
		    m_stringLength4 += m_CaretSelectPosition3
		    ulong local22 = 0

		    System.String string = m_stringLength.Substring(local22, m_stringLength4) //(Int32 startIndex, Int32 length)
		    ulong local24 = 0

		    System.String compositionString6 = UnityEngine.Input.compositionString
		      = local24.
		    ulong local28 = 0
		    System.Int32 m_CaretPosition2 = this.m_CaretPosition

		    System.String compositionString7 = UnityEngine.Input.compositionString
		    m_CaretSelectPosition3 -= m_CaretPosition2
		    m_stringLength4 = m_CaretSelectPosition3

		    System.String string2 = m_stringLength.Substring(local22, m_stringLength4) //(Int32 startIndex, Int32 length)

		    System.String string3 = System.String.Concat(string, string2) //(String str0, String str1)
		    this.m_Text = string3
		    System.Int32 m_CaretSelectPosition4 = this.m_CaretSelectPosition
		    ulong local36 = 0

		    System.String compositionString8 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength5 = compositionString8.m_stringLength
		    m_stringLength5 += m_CaretSelectPosition4
		    this.m_CaretPosition = m_stringLength5
		    System.Int32 m_stringLength6 = compositionString8.m_stringLength

		    if (m_stringLength5 > m_stringLength6)
		        this.m_CaretPosition = m_stringLength6
		    endif
            
		    return
		    . = 0
		    ulong local40 = 0

		    System.String compositionString9 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength7 = compositionString9.m_stringLength
		    m_stringLength7 += constant16
		    ulong local44 = 0

		    System.String string4 = .Substring(local44, m_stringLength7) //(Int32 startIndex, Int32 length)
		    ulong local46 = 0

		    System.String compositionString10 = UnityEngine.Input.compositionString
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local49 = 0

		    System.String compositionString11 = UnityEngine.Input.compositionString
		     -= 

		    System.String string5 = .Substring()

		    System.String string6 = System.String.Concat(string4, string5) //(String str0, String str1)
		    m_CaretPosition.m_value = string6
		    ulong local55 = 0

		    System.String compositionString12 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength8 = compositionString12.m_stringLength
		    m_stringLength8 += constant20
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (m_stringLength8 > string6)
		        . = 0
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void ForwardSpace()
		ulong local2 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		ulong local5 = 0
		System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition

		System.String compositionString2 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString2.m_stringLength
		m_stringLength += m_CaretSelectPosition

		if (compositionString2 == m_stringLength)
		    System.Int32 m_CaretPosition = this.m_CaretPosition
		    ulong local10 = 0

		    System.String compositionString3 = UnityEngine.Input.compositionString
		    System.String m_Text = this.m_Text
		    System.Int32 m_stringLength2 = compositionString3.m_stringLength
		    m_stringLength2 += m_CaretPosition

		    if (m_stringLength2 >= m_Text.m_stringLength)
                goto INSN_182869B2C
            endif
		    System.Int32 m_CaretPosition2 = this.m_CaretPosition
		    ulong local15 = 0

		    System.String compositionString4 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength3 = compositionString4.m_stringLength
		    m_stringLength3 += m_CaretPosition2
		    System.Int32 1 = 1

		    System.String string = m_Text.Remove(m_stringLength3, 1) //(Int32 startIndex, Int32 count)
		    this.m_Text = string
		else

		    this.Delete()
		endif
        
		Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent m_OnValueChange = this.m_OnValueChange

		if (m_OnValueChange == 0)
            goto INSN_182869B22
        endif
		System.String m_Text2 = this.m_Text

		m_OnValueChange.Invoke(m_Text2) //(T0 arg0)

		INSN_182869B22:

		this.UpdateLabel()

		INSN_182869B2C:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void Backspace(System.Boolean ctrl)
		System.Int32 m_CaretPosition = this.m_CaretPosition
		ulong local3 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		ulong local6 = 0
		System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition

		System.String compositionString2 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString2.m_stringLength
		m_stringLength += m_CaretSelectPosition

		if (compositionString2 == m_stringLength)
		    System.Int32 m_CaretPosition2 = this.m_CaretPosition
		    ulong local11 = 0

		    System.String compositionString3 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength2 = compositionString3.m_stringLength
		    m_CaretPosition2 += m_stringLength2

		    if (ctrl != False)

		        System.Int32 int32 = this.FindtPrevWordBegin()
		        m_CaretPosition2 = int32
		    endif
            
		    System.Int32 m_CaretPosition3 = this.m_CaretPosition
		    ulong local17 = 0

		    System.String compositionString4 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength3 = compositionString4.m_stringLength
		    m_stringLength3 -= m_CaretPosition2
		    m_stringLength3 += m_CaretPosition3

		    System.String string = m_CaretPosition.Remove(m_CaretPosition2, m_stringLength3) //(Int32 startIndex, Int32 count)
		    this.m_Text = string
		    this.m_CaretPosition = m_CaretPosition2
		    System.Int32 m_stringLength4 = string.m_stringLength

		    if (m_CaretPosition2 <= m_stringLength4)
                goto INSN_182868CC1
            endif
		    this.m_CaretPosition = m_stringLength4

		    INSN_182868CC1:
		    this.m_CaretSelectPosition = m_CaretPosition2
		    System.Int32 m_stringLength5 = string.m_stringLength

		    if (m_CaretPosition2 <= m_stringLength5)
                goto INSN_182868CE6
            endif
		    this.m_CaretSelectPosition = m_stringLength5

		    INSN_182868CE6:
		    Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent m_OnValueChange = this.m_OnValueChange

		    if (m_OnValueChange == 0)
                goto INSN_182868D58
            endif
		else

		    this.Delete()
		    Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent m_OnValueChange2 = this.m_OnValueChange

		    if (m_OnValueChange2 == 0)
                goto INSN_182868D58
            endif
		    System.String m_Text = this.m_Text
		endif
        

		m_OnValueChange2.Invoke(m_Text) //(T0 arg0)

		INSN_182868D58:

		this.UpdateLabel()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void InsertText(System.String s)
		ulong local2 = 0

		while (local2 < s.m_stringLength)

		    System.Char chars = s.Chars

		    this.Insert(chars) //(Char c)
		    local2 += 1
		endwhile
        

		this.UpdateLabel()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void Insert(System.Char c)

		System.String string = .ToString()

		this.Delete()
		System.Int32 m_CharacterLimit = this.m_CharacterLimit

		if (m_CharacterLimit > 0)
		    System.String m_Text = this.m_Text

		    if (m_Text.m_stringLength >= m_CharacterLimit)
                goto INSN_18286B3CB
            endif
		endif
        
		System.Int32 m_CaretPosition = this.m_CaretPosition

		System.String string2 = this.Insert(m_CaretPosition, string) //(Int32 startIndex, String value)
		this.m_Text = string2
		System.Int32 m_CaretPosition2 = this.m_CaretPosition
		ulong local11 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString.m_stringLength
		ulong local14 = 0
		m_stringLength += m_CaretPosition2
		this.m_CaretPosition = m_stringLength
		  = local11.

		if (m_stringLength <= string2)
            goto INSN_18286B367
        endif
		this.m_CaretPosition = string2
		this.m_CaretPosition = local14

		INSN_18286B367:
		this.m_CaretSelectPosition = m_stringLength
		  = local11.

		if (m_stringLength <= string2)
            goto INSN_18286B394
        endif
		this.m_CaretSelectPosition = string2
		this.m_CaretSelectPosition = local14

		INSN_18286B394:
		Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent m_OnValueChange = this.m_OnValueChange

		if (m_OnValueChange == 0)
            goto INSN_18286B3CB
        endif

		m_OnValueChange.Invoke(string2) //(T0 arg0)

		INSN_18286B3CB:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void SendOnValueChangedAndUpdateLabel()
		Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent m_OnValueChange = this.m_OnValueChange

		if (m_OnValueChange != 0)
		    System.String m_Text = this.m_Text

		    m_OnValueChange.Invoke(m_Text) //(T0 arg0)
		endif
        

		this.UpdateLabel()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void SendOnValueChanged()
		Engine.Console.Unity.UIHelper.ConsoleInputField/OnChangeEvent m_OnValueChange = this.m_OnValueChange

		if (m_OnValueChange != 0)
		    System.String m_Text = this.m_Text

		    m_OnValueChange.Invoke(m_Text) //(T0 arg0)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void SendOnSubmit()
		Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent m_EndEdit = this.m_EndEdit

		if (m_EndEdit != 0)
		    System.String m_Text = this.m_Text

		    m_EndEdit.Invoke(m_Text) //(T0 arg0)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void Append(System.String input)
		ulong local2 = 0
		System.Int32 m_stringLength = input.m_stringLength

		if (m_stringLength > 0)

		    System.Char chars = input.Chars

		    this.Append(chars) //(Char input)
		    local2 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void Append(System.Char input)
		Engine.Console.Unity.UIHelper.ConsoleInputField/OnValidateInput m_OnValidateInput = this.m_OnValidateInput

		if (m_OnValidateInput != 0)
		    ulong local5 = 0

		    System.String compositionString = UnityEngine.Input.compositionString

		    System.Char char = m_OnValidateInput.Invoke()
		    input = char
		endif
        

		if (input == constant4)
            goto INSN_1828684A0
        endif

		this.Insert(input) //(Char c)

		INSN_1828684A0:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void UpdateLabel()
		ulong local1 = 0
		UnityEngine.UI.Text m_TextComponent = this.m_TextComponent
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(m_TextComponent, local4) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.UI.Text m_TextComponent2 = this.m_TextComponent

		    UnityEngine.Font font = m_TextComponent2.font
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(font, local10) //(Object x, Object y)

		    if (boolean2 != False)

		        if (this.m_PreventFontCallback == False)
		            ulong local12 = 0

		            System.String compositionString = UnityEngine.Input.compositionString
		            System.String m_Text = this.m_Text

		            if (compositionString.m_stringLength > 0)
		                System.Int32 m_CaretPosition = this.m_CaretPosition
		                ulong local17 = 0

		                System.String string = m_Text.Substring(local17, m_CaretPosition) //(Int32 startIndex, Int32 length)
		                ulong local19 = 0

		                System.String compositionString2 = UnityEngine.Input.compositionString
		                System.String m_Text2 = this.m_Text
		                System.Int32 m_CaretPosition2 = this.m_CaretPosition

		                System.String string2 = m_Text2.Substring(m_CaretPosition2) //(Int32 startIndex)

		                System.String string3 = System.String.Concat(string, compositionString2, string2) //(String str0, String str1, String str2)
		            endif
                    

		            System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(m_Text) //(String value)
		            UnityEngine.UI.Graphic m_Placeholder = this.m_Placeholder
		            ulong local31 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality(m_Placeholder, local31) //(Object x, Object y)

		            if (boolean3 == False)
                        goto INSN_18286E509
                    endif
		            UnityEngine.UI.Graphic m_Placeholder2 = this.m_Placeholder

		            m_Placeholder2.enabled = isNullOrEmpty

		            INSN_18286E509:

		            if (this.m_AllowInput != False)
                        goto INSN_18286E535
                    endif
		            System.String m_Text3 = this.m_Text
		            this.m_DrawStart = 0
		            System.Int32 m_stringLength = m_Text3.m_stringLength
		            this.m_DrawEnd = m_stringLength

		            INSN_18286E535:

		            if (isNullOrEmpty != False)
                        goto INSN_18286E7F0
                    endif
		            UnityEngine.UI.Text m_TextComponent3 = this.m_TextComponent

		            UnityEngine.RectTransform rectTransform = m_TextComponent3.rectTransform

		            UnityEngine.Rect rect = .rect

		            UnityEngine.Vector2 size = .size
		            UnityEngine.UI.Text m_TextComponent4 = this.m_TextComponent

		            UnityEngine.TextGenerationSettings generationSettings = .GetGenerationSettings()
		            this.m_PreventFontCallback = True

		            UnityEngine.TextGenerator cachedInputTextGenerator = this.cachedInputTextGenerator

		            System.Boolean boolean4 = cachedInputTextGenerator.Populate()
		            this.m_PreventFontCallback = isNullOrEmpty

		            UnityEngine.TextGenerator cachedInputTextGenerator2 = this.cachedInputTextGenerator
		            System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition
		            ulong local61 = 0

		            System.String compositionString3 = UnityEngine.Input.compositionString
		            ulong local63 = 0

		            UnityEngine.Rect rectExtents = .rectExtents

		            UnityEngine.Vector2 size2 = .size

		            System.Collections.Generic.IList`1<UnityEngine.UICharInfo> characters = cachedInputTextGenerator2.characters

		            if (this.m_DrawEnd <= m_CaretSelectPosition)
                        goto INSN_18286E733
                    endif

		            if (this.m_DrawStart <= m_CaretSelectPosition)
                        goto INSN_18286E6C4
                    endif
		            this.m_DrawStart = m_CaretSelectPosition

		            INSN_18286E6C4:

		            System.Int32 characterCountVisible = cachedInputTextGenerator2.characterCountVisible
		            this.m_DrawEnd = characterCountVisible
		            ulong local73 = 0
		            System.Int32 m_DrawStart = this.m_DrawStart

		            System.Int32 characterCountVisible2 = cachedInputTextGenerator2.characterCountVisible

		            if (m_DrawStart >= characterCountVisible2)
                        goto INSN_18286E7AC
                    endif
		              = characterCountVisible2.

		            if (local73 > constant38)
                        goto INSN_18286E72B
                    endif
		            m_DrawStart += 1

		            INSN_18286E72B:
		            this.m_DrawEnd = m_DrawStart

		            INSN_18286E733:

		            System.Int32 characterCountVisible3 = cachedInputTextGenerator2.characterCountVisible

		            System.Int32 int32 = UnityEngine.Mathf.Min(m_DrawStart, characterCountVisible3) //(Int32 a, Int32 b)
		            this.m_DrawEnd = int32
		            m_DrawStart = int32
		            this.m_DrawStart = 0

		            if (int32 <= 0)
                        goto INSN_18286E7AC
                    endif
		            ulong local82 = 0
		            System.Int32 local83 = m_DrawStart - 1
		              = int32.

		            if (local82 > constant38)
                        goto INSN_18286E7A6
                    endif
		            m_DrawStart = local83
		        endwhile
                
		        goto INSN_18286E86D
                

		        INSN_18286E7A6:
		        this.m_DrawStart = m_DrawStart

		        INSN_18286E7AC:
		        System.Int32 m_stringLength2 = m_Text.m_stringLength
		        System.Int32 m_DrawEnd = this.m_DrawEnd

		        System.Int32 int322 = UnityEngine.Mathf.Min(m_DrawEnd, m_stringLength2) //(Int32 a, Int32 b)
		        m_stringLength2 = local85

		        System.String string4 = m_Text.Substring(m_stringLength2, int322) //(Int32 startIndex, Int32 length)

		        this.SetCaretVisible()

		        INSN_18286E7F0:
		        UnityEngine.UI.Text m_TextComponent5 = this.m_TextComponent

		        m_TextComponent5.text = string4

		        this.MarkGeometryAsDirty()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Boolean IsSelectionVisible()
		System.Int32 m_DrawStart = this.m_DrawStart
		ulong local3 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		System.Int32 m_DrawStart2 = this.m_DrawStart
		ulong local7 = 0

		System.String compositionString2 = UnityEngine.Input.compositionString
		System.Int32 m_DrawEnd = this.m_DrawEnd
		ulong local12 = 0

		System.String compositionString3 = UnityEngine.Input.compositionString
		System.Int32 m_DrawEnd2 = this.m_DrawEnd
		ulong local17 = 0

		System.String compositionString4 = UnityEngine.Input.compositionString
		return True
		ulong local21 = 0
		return local21
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	static System.Int32 GetLineStartPosition(UnityEngine.TextGenerator gen, System.Int32 line)

		System.Collections.Generic.IList`1<UnityEngine.UILineInfo> lines = gen.lines

		System.Int32 int32 = UnityEngine.Mathf.Clamp()
		line = int32

		System.Collections.Generic.IList`1<UnityEngine.UILineInfo> lines2 = gen.lines
		ulong local10 = 0

		if (local10 < local11)
		    local10 += local10

		    if (local10 == local11)
                goto INSN_18286B093
            endif
		    local10 += 1
		endif
        
		  = lines2.
		return constant14

		INSN_18286B093:
		lines2 += lines2
		 += 312
		 += constant9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	static System.Int32 GetLineEndPosition(UnityEngine.TextGenerator gen, System.Int32 line)
		ulong local3 = 0

		System.Int32 int32 = UnityEngine.Mathf.Max(line, local3) //(Int32 a, Int32 b)
		line = int32

		System.Collections.Generic.IList`1<UnityEngine.UILineInfo> lines = gen.lines
		line += 1

		System.Int32 characterCountVisible = gen.characterCountVisible
		return characterCountVisible

		System.Collections.Generic.IList`1<UnityEngine.UILineInfo> lines2 = gen.lines
		return constant13
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void SetDrawRangeToContainCaretPosition(UnityEngine.TextGenerator gen, System.Int32 caretPos, System.Int32& drawStart, System.Int32& drawEnd)
		ulong local5 = 0

		UnityEngine.Rect rectExtents = .rectExtents

		UnityEngine.Vector2 size = .size

		System.Collections.Generic.IList`1<UnityEngine.UICharInfo> characters = gen.characters

		if (constant10 > caretPos)
		    drawStart.m_value = caretPos
		endif
        

		System.Int32 characterCountVisible = gen.characterCountVisible
		ulong local15 = 0

		System.Int32 characterCountVisible2 = gen.characterCountVisible

		if (constant11 >= characterCountVisible2)
            goto INSN_18286DA9A
        endif
		  = characterCountVisible2.

		if (local15 > size)
            goto INSN_18286DA97
        endif
		 += 1

		INSN_18286DA97:

		INSN_18286DA9A:
		return

		System.Int32 characterCountVisible3 = gen.characterCountVisible

		System.Int32 int32 = UnityEngine.Mathf.Min()

		if (constant11 <= 0)
            goto INSN_18286DA9A
        endif
		ulong local24 = 0
		  = int32.

		if (local24 > constant16)
            goto INSN_18286DB2F
        endif
		endwhile
    
		goto INSN_18286DB37
    

		INSN_18286DB2F:
		drawStart.m_value = gen

		INSN_18286DB37:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void MarkGeometryAsDirty()

		UnityEngine.UI.CanvasUpdateRegistry.RegisterCanvasElementForGraphicRebuild(this) //(ICanvasElement element)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void Rebuild(UnityEngine.UI.CanvasUpdate update)

		if (update == 4)

		    this.UpdateGeometry()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void UpdateGeometry()

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
		    UnityEngine.UI.Text m_TextComponent = this.m_TextComponent
		    ulong local6 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(m_TextComponent, local6) //(Object x, Object y)

		    if (boolean2 != False)

		        UnityEngine.Transform transform = base.transform

		        System.String name = transform.name

		        System.String string = System.String.Concat(name, " Input Caret") //(String str0, String str1)
		        UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		        gameObject..ctor(string) //(String name)
		        System.Int32 52 = 52

		        gameObject.hideFlags = 52

		        UnityEngine.Transform transform2 = gameObject.transform
		        UnityEngine.UI.Text m_TextComponent2 = this.m_TextComponent

		        UnityEngine.Transform transform3 = m_TextComponent2.transform

		        UnityEngine.Transform parent = transform3.parent

		        transform2.parentInternal = parent

		        UnityEngine.Transform transform4 = gameObject.transform

		        transform4.SetAsFirstSibling()

		        UnityEngine.GameObject gameObject2 = base.gameObject

		        System.Int32 layer = gameObject2.layer

		        gameObject.layer = layer

		        UnityEngine.RectTransform rectTransform = gameObject.AddComponent<UnityEngine.RectTransform>()
		        this.caretRectTrans = rectTransform

		        UnityEngine.CanvasRenderer canvasRenderer = gameObject.AddComponent<UnityEngine.CanvasRenderer>()
		        this.m_CachedInputRenderer = canvasRenderer
		        ulong local35 = 0

		        UnityEngine.Material defaultGraphicMaterial = UnityEngine.UI.Graphic.defaultGraphicMaterial
		        ulong local38 = 0

		        transform2.SetMaterial(defaultGraphicMaterial, local38) //(Material material, Texture texture)

		        UnityEngine.UI.LayoutElement layoutElement = gameObject.AddComponent<UnityEngine.UI.LayoutElement>()
		        System.Int64 local40 = 1

		        layoutElement.ignoreLayout = local40

		        this.AssignPositioningIfNeeded()
		    endif
            

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality()

		    if (boolean3 != False)
                goto INSN_18286E2E6
            endif
		    System.Collections.Generic.List`1<UnityEngine.UIVertex> m_Vbo = this.m_Vbo

		    this.OnFillVBO(m_Vbo) //(List`1 vbo)
		    System.Collections.Generic.List`1<UnityEngine.UIVertex> m_Vbo2 = this.m_Vbo
		    ulong local48 = 0

		    if ( <= local48)
                goto INSN_18286E2A1
            endif
		    System.Collections.Generic.List`1<UnityEngine.Color> _CaretMeshColors = this._CaretMeshColors

		    _CaretMeshColors.Clear()
		    System.Collections.Generic.List`1<UnityEngine.Vector3> _CaretMeshVertices = this._CaretMeshVertices

		    _CaretMeshVertices.Clear()
		    System.Collections.Generic.List`1<System.Int32> _CaretMeshTriangles = this._CaretMeshTriangles

		    _CaretMeshTriangles.Clear()
		    System.Collections.Generic.List`1<System.Int32> _CaretMeshTriangles2 = this._CaretMeshTriangles
		    ulong local53 = 0

		    _CaretMeshTriangles2.Add(local53) //(T item)
		    System.Collections.Generic.List`1<System.Int32> _CaretMeshTriangles3 = this._CaretMeshTriangles
		    System.Int32 1 = 1

		    _CaretMeshTriangles3.Add(1) //(T item)
		    System.Collections.Generic.List`1<System.Int32> _CaretMeshTriangles4 = this._CaretMeshTriangles
		    System.Int32 2 = 2

		    _CaretMeshTriangles4.Add(2) //(T item)
		    System.Collections.Generic.List`1<System.Int32> _CaretMeshTriangles5 = this._CaretMeshTriangles
		    System.Int32 2 = 2

		    _CaretMeshTriangles5.Add(2) //(T item)
		    System.Collections.Generic.List`1<System.Int32> _CaretMeshTriangles6 = this._CaretMeshTriangles
		    System.Int32 3 = 3

		    _CaretMeshTriangles6.Add(3) //(T item)
		    System.Collections.Generic.List`1<System.Int32> _CaretMeshTriangles7 = this._CaretMeshTriangles
		    ulong local59 = 0

		    _CaretMeshTriangles7.Add(local59) //(T item)
		    System.Collections.Generic.List`1<UnityEngine.UIVertex> m_Vbo3 = this.m_Vbo

		    while (local48 < )
		        System.Collections.Generic.List`1<UnityEngine.Vector3> _CaretMeshVertices2 = this._CaretMeshVertices
		        ulong local62 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = m_Vbo3._items
		        T t = _items[local48]

		        _CaretMeshVertices2.Add()
		        System.Collections.Generic.List`1<UnityEngine.UIVertex> m_Vbo4 = this.m_Vbo
		        System.Collections.Generic.List`1<UnityEngine.Color> _CaretMeshColors2 = this._CaretMeshColors
		        ulong local68 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        UnityEngine.Color color = UnityEngine.Color32.op_Implicit(local68) //(Color32 c)

		        _CaretMeshColors2.Add()
		        System.Collections.Generic.List`1<UnityEngine.UIVertex> m_Vbo5 = this.m_Vbo
		        local48 += 1
		        local48 += 108
		    endwhile
            
		    UnityEngine.Mesh _CaretMesh = this._CaretMesh
		    System.Collections.Generic.List`1<UnityEngine.Vector3> _CaretMeshVertices3 = this._CaretMeshVertices

		    _CaretMesh.SetVertices(_CaretMeshVertices3) //(List`1 inVertices)
		    UnityEngine.Mesh _CaretMesh2 = this._CaretMesh
		    System.Collections.Generic.List`1<System.Int32> _CaretMeshTriangles8 = this._CaretMeshTriangles
		    ulong local80 = 0

		    _CaretMesh2.SetTriangles(_CaretMeshTriangles8, local80) //(List`1 triangles, Int32 submesh)
		    UnityEngine.Mesh _CaretMesh3 = this._CaretMesh
		    System.Collections.Generic.List`1<UnityEngine.Color> _CaretMeshColors3 = this._CaretMeshColors

		    _CaretMesh3.SetColors(_CaretMeshColors3) //(List`1 inColors)
		    System.Collections.Generic.List`1<UnityEngine.UIVertex> m_Vbo6 = this.m_Vbo

		    INSN_18286E2A1:

		    if ( == local48)
                goto INSN_18286E2BE
            endif
		    UnityEngine.Mesh _CaretMesh4 = this._CaretMesh

		    INSN_18286E2BE:

		    _CaretMesh3.SetMesh(_CaretMesh4) //(Mesh mesh)
		    System.Collections.Generic.List`1<UnityEngine.UIVertex> m_Vbo7 = this.m_Vbo

		    m_Vbo7.Clear()

		    INSN_18286E2E6:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void AssignPositioningIfNeeded()
		UnityEngine.UI.Text m_TextComponent = this.m_TextComponent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(m_TextComponent, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform caretRectTrans = this.caretRectTrans
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(caretRectTrans, local7) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.RectTransform caretRectTrans2 = this.caretRectTrans

		        UnityEngine.Vector3 localPosition = caretRectTrans.localPosition
		        UnityEngine.UI.Text m_TextComponent2 = this.m_TextComponent

		        UnityEngine.RectTransform rectTransform = m_TextComponent2.rectTransform

		        UnityEngine.Vector3 localPosition2 = m_TextComponent2.localPosition

		        System.Boolean boolean3 = UnityEngine.Vector3.op_Inequality()

		        if (boolean3 == False)
		            UnityEngine.RectTransform caretRectTrans3 = this.caretRectTrans

		            UnityEngine.Quaternion localRotation = m_TextComponent2.localRotation
		            UnityEngine.UI.Text m_TextComponent3 = this.m_TextComponent

		            UnityEngine.RectTransform rectTransform2 = m_TextComponent3.rectTransform

		            UnityEngine.Quaternion localRotation2 = m_TextComponent3.localRotation

		            System.Boolean boolean4 = UnityEngine.Quaternion.op_Inequality()

		            if (boolean4 == False)
		                UnityEngine.RectTransform caretRectTrans4 = this.caretRectTrans

		                UnityEngine.Vector3 localScale = m_TextComponent3.localScale
		                UnityEngine.UI.Text m_TextComponent4 = this.m_TextComponent

		                UnityEngine.RectTransform rectTransform3 = m_TextComponent4.rectTransform

		                UnityEngine.Vector3 localScale2 = m_TextComponent4.localScale

		                System.Boolean boolean5 = UnityEngine.Vector3.op_Inequality()

		                if (boolean5 == False)
		                    UnityEngine.RectTransform caretRectTrans5 = this.caretRectTrans

		                    UnityEngine.Vector2 anchorMin = caretRectTrans5.anchorMin
		                    UnityEngine.UI.Text m_TextComponent5 = this.m_TextComponent

		                    UnityEngine.RectTransform rectTransform4 = m_TextComponent5.rectTransform

		                    UnityEngine.Vector2 anchorMin2 = rectTransform4.anchorMin
		                    UnityEngine.RectTransform caretRectTrans6 = this.caretRectTrans

		                    UnityEngine.Vector2 anchorMax = caretRectTrans6.anchorMax
		                    UnityEngine.UI.Text m_TextComponent6 = this.m_TextComponent

		                    UnityEngine.RectTransform rectTransform5 = m_TextComponent6.rectTransform

		                    UnityEngine.Vector2 anchorMax2 = rectTransform5.anchorMax
		                    UnityEngine.RectTransform caretRectTrans7 = this.caretRectTrans

		                    UnityEngine.Vector2 anchoredPosition = caretRectTrans7.anchoredPosition
		                    UnityEngine.UI.Text m_TextComponent7 = this.m_TextComponent

		                    UnityEngine.RectTransform rectTransform6 = m_TextComponent7.rectTransform

		                    UnityEngine.Vector2 anchoredPosition2 = rectTransform6.anchoredPosition
		                    UnityEngine.RectTransform caretRectTrans8 = this.caretRectTrans

		                    UnityEngine.Vector2 sizeDelta = caretRectTrans8.sizeDelta
		                    UnityEngine.UI.Text m_TextComponent8 = this.m_TextComponent

		                    UnityEngine.RectTransform rectTransform7 = m_TextComponent8.rectTransform

		                    UnityEngine.Vector2 sizeDelta2 = rectTransform7.sizeDelta
		                    UnityEngine.RectTransform caretRectTrans9 = this.caretRectTrans

		                    UnityEngine.Vector2 pivot = caretRectTrans9.pivot
		                    UnityEngine.UI.Text m_TextComponent9 = this.m_TextComponent

		                    UnityEngine.RectTransform rectTransform8 = m_TextComponent9.rectTransform

		                    UnityEngine.Vector2 pivot2 = rectTransform8.pivot
		                endif
                        
		                UnityEngine.UI.Text m_TextComponent10 = this.m_TextComponent
		                UnityEngine.RectTransform caretRectTrans10 = this.caretRectTrans

		                UnityEngine.RectTransform rectTransform9 = m_TextComponent10.rectTransform

		                UnityEngine.Vector3 localPosition3 = m_TextComponent10.localPosition

		                caretRectTrans10.set_localPosition()
		                UnityEngine.UI.Text m_TextComponent11 = this.m_TextComponent
		                UnityEngine.RectTransform caretRectTrans11 = this.caretRectTrans

		                UnityEngine.RectTransform rectTransform10 = m_TextComponent11.rectTransform

		                UnityEngine.Quaternion localRotation3 = m_TextComponent11.localRotation

		                caretRectTrans11.set_localRotation()
		                UnityEngine.UI.Text m_TextComponent12 = this.m_TextComponent
		                UnityEngine.RectTransform caretRectTrans12 = this.caretRectTrans

		                UnityEngine.RectTransform rectTransform11 = m_TextComponent12.rectTransform

		                UnityEngine.Vector3 localScale3 = m_TextComponent12.localScale

		                caretRectTrans12.set_localScale()
		                UnityEngine.UI.Text m_TextComponent13 = this.m_TextComponent
		                UnityEngine.RectTransform caretRectTrans13 = this.caretRectTrans

		                UnityEngine.RectTransform rectTransform12 = m_TextComponent13.rectTransform

		                UnityEngine.Vector2 anchorMin3 = rectTransform12.anchorMin

		                caretRectTrans13.anchorMin = anchorMin3
		                UnityEngine.UI.Text m_TextComponent14 = this.m_TextComponent
		                UnityEngine.RectTransform caretRectTrans14 = this.caretRectTrans

		                UnityEngine.RectTransform rectTransform13 = m_TextComponent14.rectTransform

		                UnityEngine.Vector2 anchorMax3 = rectTransform13.anchorMax

		                caretRectTrans14.anchorMax = anchorMax3
		                UnityEngine.UI.Text m_TextComponent15 = this.m_TextComponent
		                UnityEngine.RectTransform caretRectTrans15 = this.caretRectTrans

		                UnityEngine.RectTransform rectTransform14 = m_TextComponent15.rectTransform

		                UnityEngine.Vector2 anchoredPosition3 = rectTransform14.anchoredPosition

		                caretRectTrans15.anchoredPosition = anchoredPosition3
		                UnityEngine.UI.Text m_TextComponent16 = this.m_TextComponent
		                UnityEngine.RectTransform caretRectTrans16 = this.caretRectTrans

		                UnityEngine.RectTransform rectTransform15 = m_TextComponent16.rectTransform

		                UnityEngine.Vector2 sizeDelta3 = rectTransform15.sizeDelta

		                caretRectTrans16.sizeDelta = sizeDelta3
		                UnityEngine.UI.Text m_TextComponent17 = this.m_TextComponent
		                UnityEngine.RectTransform caretRectTrans17 = this.caretRectTrans

		                UnityEngine.RectTransform rectTransform16 = m_TextComponent17.rectTransform

		                UnityEngine.Vector2 pivot3 = rectTransform16.pivot

		                caretRectTrans17.pivot = pivot3
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnFillVBO(System.Collections.Generic.List`1<UnityEngine.UIVertex> vbo)
		ulong local2 = 0

		if (this.m_AllowInput != local2)
		    UnityEngine.UI.Text m_TextComponent = this.m_TextComponent

		    UnityEngine.RectTransform rectTransform = m_TextComponent.rectTransform

		    UnityEngine.Rect rect = .rect

		    UnityEngine.Vector2 size = .size
		    UnityEngine.UI.Text m_TextComponent2 = this.m_TextComponent

		    UnityEngine.TextAnchor alignment = m_TextComponent2.alignment
		    System.Int32 local14 = alignment.value__

		    UnityEngine.Vector2 textAnchorPivot = UnityEngine.UI.Text.GetTextAnchorPivot()
		    ulong local17 = 0

		    UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		    [instruction error - managed method being called is null]

		    System.Single xMax = .xMax

		    System.Single single = UnityEngine.Mathf.Lerp()

		    [instruction error - managed method being called is null]

		    System.Single yMax = .yMax
		    xMax = yMax
		    yMax = single

		    System.Single single2 = UnityEngine.Mathf.Lerp()
		    UnityEngine.UI.Text m_TextComponent3 = this.m_TextComponent
		    single = single2
		    ulong local30 = 0

		    UnityEngine.Vector2 vector2 = m_TextComponent3.PixelAdjustPoint()
		      = size * .
		      =  * .
		    ulong local33 = 0

		    System.String compositionString = UnityEngine.Input.compositionString
		    ulong local36 = 0
		    System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition

		    System.String compositionString2 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength = compositionString2.m_stringLength
		    m_stringLength += m_CaretSelectPosition

		    if (compositionString2 == m_stringLength)
                goto INSN_18286CFFD
            endif

		    this.GenerateHightlight(vbo, local30) //(List`1 vbo, Vector2 roundingOffset)
		endif
        
		return

		INSN_18286CFFD:

		.GenerateCursor()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void GenerateCursor(System.Collections.Generic.List`1<UnityEngine.UIVertex> vbo, UnityEngine.Vector2 roundingOffset)
		ulong local3 = 0

		if (this.m_CaretVisible != local3)
		    ulong local4 = 0
		    System.Int64 local5 = 4
		    UnityEngine.UIVertex[] local6 = new UnityEngine.UIVertex[4]
		    this.m_CursorVerts = local6

		    while (local4 < local6.Length)
		        UnityEngine.UIVertex simpleVert = UnityEngine.UIVertex.simpleVert
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		        UnityEngine.UI.Text m_TextComponent = this.m_TextComponent

		        UnityEngine.Color color = .color

		        UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		        System.Int64 local12 = local4 * 108
		        local12. = color32
		        ulong local13 = 0

		        UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		        UnityEngine.Vector4 vector4 = UnityEngine.Vector4.op_Implicit(local13) //(Vector2 v)
		        local4 += 1
		        local12. = constant30
		    endwhile
            
		    UnityEngine.UI.Text m_TextComponent2 = this.m_TextComponent

		    System.Int32 fontSize = m_TextComponent2.fontSize
		    System.Int32 m_CaretPosition = this.m_CaretPosition
		    ulong local21 = 0

		    System.String compositionString = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength = compositionString.m_stringLength
		    ulong local25 = 0
		    m_stringLength += m_CaretPosition

		    System.Int32 int32 = UnityEngine.Mathf.Max(local25, m_stringLength) //(Int32 a, Int32 b)
		    UnityEngine.UI.Text m_TextComponent3 = this.m_TextComponent

		    UnityEngine.TextGenerator cachedTextGenerator = m_TextComponent3.cachedTextGenerator

		    if (cachedTextGenerator == 0)
                goto INSN_18286A2CD
            endif

		    System.Collections.Generic.IList`1<UnityEngine.UICharInfo> characters = cachedTextGenerator.characters

		    if (characters <= int32)
                goto INSN_18286A2CD
            endif
		    UnityEngine.UI.Text m_TextComponent4 = this.m_TextComponent

		    System.Boolean resizeTextForBestFit = m_TextComponent4.resizeTextForBestFit

		    if (resizeTextForBestFit == False)
                goto INSN_182869E9D
            endif

		    System.Int32 fontSizeUsedForBestFit = cachedTextGenerator.fontSizeUsedForBestFit
		    UnityEngine.UI.Text m_TextComponent5 = this.m_TextComponent

		    System.Single pixelsPerUnit = m_TextComponent5.pixelsPerUnit

		    INSN_182869E9D:
		    ulong local41 = 0

		    UnityEngine.Vector2 zero2 = UnityEngine.Vector2.zero

		    System.Int32 characterCountVisible = cachedTextGenerator.characterCountVisible
		    characterCountVisible += 1

		    if (int32 != 0)
                goto INSN_182869F23
            endif

		    System.Collections.Generic.IList`1<UnityEngine.UICharInfo> characters2 = cachedTextGenerator.characters
		      = characters2.

		    INSN_182869F23:
		    UnityEngine.UI.Text m_TextComponent6 = this.m_TextComponent

		    System.Single pixelsPerUnit2 = m_TextComponent6.pixelsPerUnit
		    UnityEngine.UI.Text m_TextComponent7 = this.m_TextComponent

		    UnityEngine.RectTransform rectTransform = m_TextComponent7.rectTransform

		    UnityEngine.Rect rect = m_TextComponent7.rect

		    System.Single xMax = .xMax

		    if ( <= xMax)
                goto INSN_182869FCC
            endif
		    UnityEngine.UI.Text m_TextComponent8 = this.m_TextComponent

		    UnityEngine.RectTransform rectTransform2 = m_TextComponent8.rectTransform

		    UnityEngine.Rect rect2 = m_TextComponent8.rect

		    System.Single xMax2 = .xMax

		    INSN_182869FCC:
		    ulong local67 = 0

		    UnityEngine.Vector2 zero3 = UnityEngine.Vector2.zero

		    if (local4 < zero3.downVector)
		        System.Int64 local69 = local4 * 108

		        vbo.Add()
		        local4 += 1

		        if (local4 == 0)
		        endwhile
                
		        goto INSN_18286A2A8
                

		        if (local4 < )
		            System.Int64 local72 = local4 * 108

		            vbo.Add()
		            local4 += 1

		            if (local4 == 0)
		            endwhile
                    
		            goto INSN_18286A2A8
                    
		        else
		            ulong local75 = 0

		            System.Int32 height = UnityEngine.Screen.height

		            UnityEngine.Input.compositionCursorPos = local75

		            INSN_18286A2CD:
		        endif
                
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void CreateCursorVerts()
		UnityEngine.UIVertex[] local1 = new UnityEngine.UIVertex[4]
		this.m_CursorVerts = local1
		ulong local2 = 0

		while (local2 < local1.Length)
		    UnityEngine.UIVertex simpleVert = UnityEngine.UIVertex.simpleVert
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    UnityEngine.UI.Text m_TextComponent = this.m_TextComponent

		    UnityEngine.Color color = .color

		    UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		    System.Int64 local10 = local2 * 108
		    local10. = color32
		    ulong local11 = 0

		    UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		    UnityEngine.Vector4 vector4 = UnityEngine.Vector4.op_Implicit()
		    local2 += 1
		    local10. = constant28
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Single SumLineHeights(System.Int32 endLine, UnityEngine.TextGenerator generator)
		ulong local3 = 0
		ulong local4 = 0

		if (endLine > 0)

		    System.Collections.Generic.IList`1<UnityEngine.UILineInfo> lines = generator.lines

		    if (local3 < local7)
		        local3 += local3

		        if (local3 == local7)
                    goto INSN_18286DC55
                endif
		        local3 += 1
		    endif
            
		      = lines.
		    local3 += 1
		endwhile
        
		goto INSN_18286DC6C
        
		return local4

		INSN_18286DC55:
		lines += lines
		 += 312
		 += constant7

		INSN_18286DC6C:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void GenerateHightlight(System.Collections.Generic.List`1<UnityEngine.UIVertex> vbo, UnityEngine.Vector2 roundingOffset)
		System.Int32 m_CaretPosition = this.m_CaretPosition
		ulong local4 = 0
		ulong local5 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString.m_stringLength
		ulong local9 = 0
		m_stringLength += m_CaretPosition

		System.Int32 int32 = UnityEngine.Mathf.Max(local9, m_stringLength) //(Int32 a, Int32 b)
		System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition
		ulong local12 = 0

		System.String compositionString2 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength2 = compositionString2.m_stringLength
		ulong local16 = 0
		m_stringLength2 += m_CaretSelectPosition

		System.Int32 int322 = UnityEngine.Mathf.Max(local16, m_stringLength2) //(Int32 a, Int32 b)

		if (int32 > int322)
		    int322 = int32
		    int32 = int322
		endif
        
		UnityEngine.UI.Text m_TextComponent = this.m_TextComponent

		UnityEngine.TextGenerator cachedTextGenerator = m_TextComponent.cachedTextGenerator
		UnityEngine.UI.Text m_TextComponent2 = this.m_TextComponent
		ulong local22 = 0

		System.Int32 fontSize = m_TextComponent2.fontSize
		UnityEngine.UI.Text m_TextComponent3 = this.m_TextComponent

		System.Boolean resizeTextForBestFit = m_TextComponent3.resizeTextForBestFit

		if (resizeTextForBestFit == False)
            goto INSN_18286A5C2
        endif

		System.Int32 fontSizeUsedForBestFit = cachedTextGenerator.fontSizeUsedForBestFit
		UnityEngine.UI.Text m_TextComponent4 = this.m_TextComponent

		System.Single pixelsPerUnit = m_TextComponent4.pixelsPerUnit

		INSN_18286A5C2:

		UnityEngine.TextGenerator cachedInputTextGenerator = this.cachedInputTextGenerator

		if (cachedInputTextGenerator == 0)
            goto INSN_18286A65F
        endif

		UnityEngine.TextGenerator cachedInputTextGenerator2 = this.cachedInputTextGenerator

		System.Collections.Generic.IList`1<UnityEngine.UILineInfo> lines = cachedInputTextGenerator2.lines

		if (lines <= 0)
            goto INSN_18286A65F
        endif

		UnityEngine.TextGenerator cachedInputTextGenerator3 = this.cachedInputTextGenerator

		System.Collections.Generic.IList`1<UnityEngine.UILineInfo> lines2 = cachedInputTextGenerator3.lines

		INSN_18286A65F:
		UnityEngine.UI.Text m_TextComponent5 = this.m_TextComponent

		System.Boolean resizeTextForBestFit2 = m_TextComponent5.resizeTextForBestFit

		if (resizeTextForBestFit2 == False)
            goto INSN_18286A6AF
        endif

		UnityEngine.TextGenerator cachedInputTextGenerator4 = this.cachedInputTextGenerator

		if (cachedInputTextGenerator4 == 0)
            goto INSN_18286A6AF
        endif

		UnityEngine.TextGenerator cachedInputTextGenerator5 = this.cachedInputTextGenerator

		System.Int32 fontSizeUsedForBestFit2 = cachedInputTextGenerator5.fontSizeUsedForBestFit

		INSN_18286A6AF:
		ulong local55 = 0

		System.Int32 lineEndPosition = Engine.Console.Unity.UIHelper.ConsoleInputField.GetLineEndPosition(cachedTextGenerator, local55) //(TextGenerator gen, Int32 line)
		UnityEngine.UIVertex simpleVert = UnityEngine.UIVertex.simpleVert
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		ulong local58 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		UnityEngine.Vector4 vector4 = UnityEngine.Vector4.op_Implicit(local58) //(Vector2 v)

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit(local58) //(Color c)

		System.Int32 characterCountVisible = cachedTextGenerator.characterCountVisible

		if (int32 < characterCountVisible)
		    System.Int32 local67 = int32 + 1

		    if (local67 != lineEndPosition)

		        if (int32 == int322)
		        endif
                

		        System.Collections.Generic.IList`1<UnityEngine.UICharInfo> characters = cachedTextGenerator.characters

		        System.Collections.Generic.IList`1<UnityEngine.UICharInfo> characters2 = cachedTextGenerator.characters
		        UnityEngine.UI.Text m_TextComponent6 = this.m_TextComponent
		          = characters2.

		        System.Single pixelsPerUnit2 = m_TextComponent6.pixelsPerUnit
		        UnityEngine.UI.Text m_TextComponent7 = this.m_TextComponent

		        System.Single pixelsPerUnit3 = m_TextComponent7.pixelsPerUnit
		        UnityEngine.UI.Text m_TextComponent8 = this.m_TextComponent

		        System.Single pixelsPerUnit4 = m_TextComponent8.pixelsPerUnit
		        UnityEngine.UI.Text m_TextComponent9 = this.m_TextComponent

		        UnityEngine.RectTransform rectTransform = m_TextComponent9.rectTransform

		        UnityEngine.Rect rect = m_TextComponent9.rect

		        System.Single xMax = .xMax

		        if (characters2 <= xMax)
		            UnityEngine.UI.Text m_TextComponent10 = this.m_TextComponent

		            UnityEngine.RectTransform rectTransform2 = m_TextComponent10.rectTransform

		            UnityEngine.Rect rect2 = m_TextComponent10.rect

		            [instruction error - managed method being called is null]

		            if (constant60 <= characters2)
                        goto INSN_18286A997
                    endif
		        endif
                
		        UnityEngine.UI.Text m_TextComponent11 = this.m_TextComponent

		        UnityEngine.RectTransform rectTransform3 = m_TextComponent11.rectTransform

		        UnityEngine.Rect rect3 = m_TextComponent11.rect
		        ulong local103 = 0

		        System.Single xMax2 = .xMax

		        INSN_18286A997:

		        int32.Add(local103) //(T item)

		        int32.Add(local103) //(T item)

		        int32.Add(local103) //(T item)

		        int32.Add(local103) //(T item)
		        int32 = local67
		        int32 += 1

		        System.Int32 lineEndPosition2 = Engine.Console.Unity.UIHelper.ConsoleInputField.GetLineEndPosition(cachedTextGenerator, int32) //(TextGenerator gen, Int32 line)
		        lineEndPosition = lineEndPosition2
		    endif
            
		    int32 = local67

		    if (local67 > int322)
		    endwhile
            
		    goto INSN_18286ACAA
            
		    return

		    INSN_18286ACAA:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void ActivateInputField()
		UnityEngine.UI.Text m_TextComponent = this.m_TextComponent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(m_TextComponent, local3) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.UI.Text m_TextComponent2 = this.m_TextComponent

		    UnityEngine.Font font = m_TextComponent2.font
		    ulong local9 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(font, local9) //(Object x, Object y)

		    if (boolean2 == False)

		        System.Boolean isActive = this.IsActive()

		        if (isActive != False)

		            System.Boolean isInteractable = this.IsInteractable()

		            if (isInteractable != False)
		                this.m_ShouldActivateNextUpdate = True
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void ActivateInputFieldInternal()
		ulong local1 = 0

		UnityEngine.EventSystems.EventSystem current = UnityEngine.EventSystems.EventSystem.current
		UnityEngine.GameObject m_CurrentSelected = current.m_CurrentSelected

		UnityEngine.GameObject gameObject = base.gameObject

		System.Boolean boolean = UnityEngine.Object.op_Inequality(m_CurrentSelected, gameObject) //(Object x, Object y)

		if (boolean != False)
		    ulong local8 = 0

		    UnityEngine.EventSystems.EventSystem current2 = UnityEngine.EventSystems.EventSystem.current

		    UnityEngine.GameObject gameObject2 = base.gameObject

		    current2.SetSelectedGameObject(gameObject2) //(GameObject selected)
		endif
        
		System.Int32 1 = 1

		UnityEngine.Input.imeCompositionMode = 1
		System.String m_Text = this.m_Text
		System.Int32 m_stringLength = m_Text.m_stringLength
		ulong local16 = 0
		this.m_CaretPosition = m_stringLength
		System.Int32 m_stringLength2 = m_Text.m_stringLength

		if (m_stringLength <= m_stringLength2)
            goto INSN_18286819A
        endif
		this.m_CaretPosition = m_stringLength2
		this.m_CaretPosition = local16

		INSN_18286819A:
		this.m_CaretSelectPosition = local16
		System.Int32 m_stringLength3 = m_Text.m_stringLength
		this.m_CaretSelectPosition = m_stringLength3
		this.m_AllowInput = True
		this.m_OriginalText = m_Text
		this.m_WasCanceled = False

		if (this.m_AllowInput == False)
            goto INSN_182868201
        endif
		ulong local19 = 0
		this.m_CaretVisible = True

		System.Single unscaledTime = UnityEngine.Time.unscaledTime
		this.m_BlinkStartTime = unscaledTime

		this.SetCaretActive()

		INSN_182868201:

		this.UpdateLabel()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnSelect(UnityEngine.EventSystems.BaseEventData eventData)

		base.OnSelect(eventData) //(BaseEventData eventData)

		this.ActivateInputField()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)

		if (eventData.<button>k__BackingField == 0)

		    this.ActivateInputField()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void DeactivateInputField()

		if (this.m_AllowInput != False)
		    UnityEngine.UI.Text m_TextComponent = this.m_TextComponent
		    this.m_HasDoneFocusTransition = False
		    this.m_AllowInput = False
		    ulong local3 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(m_TextComponent, local3) //(Object x, Object y)

		    if (boolean != False)

		        System.Boolean isInteractable = this.IsInteractable()

		        if (isInteractable != False)

		            if (this.m_WasCanceled != False)
		                System.String m_OriginalText = this.m_OriginalText

		                this.text = m_OriginalText
		            endif
                    
		            ulong local8 = 0
		            this.m_CaretPosition = local8
		            Engine.Console.Unity.UIHelper.ConsoleInputField/SubmitEvent m_EndEdit = this.m_EndEdit

		            if (m_EndEdit == 0)
                        goto INSN_182869155
                    endif
		            System.String m_Text = this.m_Text

		            m_EndEdit.Invoke(m_Text) //(T0 arg0)

		            INSN_182869155:
		            ulong local12 = 0

		            UnityEngine.Input.imeCompositionMode = local12
		        endif
                

		        UnityEngine.UI.CanvasUpdateRegistry.RegisterCanvasElementForGraphicRebuild(this) //(ICanvasElement element)
		        return
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnDeselect(UnityEngine.EventSystems.BaseEventData eventData)

		this.DeactivateInputField()

		base.OnDeselect(eventData) //(BaseEventData eventData)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void OnSubmit(UnityEngine.EventSystems.BaseEventData eventData)

		System.Boolean isActive = this.IsActive()

		if (isActive != False)

		    System.Boolean isInteractable = this.IsInteractable()

		    if (isInteractable != False)

		        if (this.m_AllowInput == False)
		            this.m_ShouldActivateNextUpdate = True
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void DoStateTransition(UnityEngine.UI.Selectable/SelectionState state, System.Boolean instant)

		if (this.m_HasDoneFocusTransition == False)

		    if (state == 2)
		        this.m_HasDoneFocusTransition = True

		        base.DoStateTransition(state, instant) //(SelectionState state, Boolean instant)
		        return
		    endif
            
		endif
        

		base.DoStateTransition(state, instant) //(SelectionState state, Boolean instant)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void GraphicUpdateComplete()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void LayoutComplete()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Int32 get_caretPosition()
		System.Int32 m_CaretPosition = this.m_CaretPosition
		ulong local2 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString.m_stringLength
		m_stringLength += m_CaretPosition
		return m_stringLength
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_caretPosition(System.Int32 value)
		this.m_CaretPosition = value
		System.String m_Text = this.m_Text
		System.Int32 m_stringLength = m_Text.m_stringLength

		if (value > m_stringLength)
		    this.m_CaretPosition = m_stringLength
		    return
		    this.m_CaretPosition = 0
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Int32 get_caretSelectPos()
		System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition
		ulong local2 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString.m_stringLength
		m_stringLength += m_CaretSelectPosition
		return m_stringLength
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void set_caretSelectPos(System.Int32 value)
		this.m_CaretSelectPosition = value
		System.String m_Text = this.m_Text
		System.Int32 m_stringLength = m_Text.m_stringLength

		if (value > m_stringLength)
		    this.m_CaretSelectPosition = m_stringLength
		    return
		    this.m_CaretSelectPosition = 0
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void AddSelectedTextToEnd(System.String selection)
		ulong local3 = 0

		this.MoveTextEnd(local3) //(Boolean shift)
		System.String m_Text = this.m_Text

		System.String string = System.String.Concat(m_Text, selection) //(String str0, String str1)

		this.text = string
		System.String m_Text2 = this.m_Text
		System.Int32 m_stringLength = m_Text2.m_stringLength
		this.m_CaretSelectPosition = m_stringLength
		System.Int32 m_stringLength2 = m_Text2.m_stringLength

		if (m_stringLength > m_stringLength2)
		    this.m_CaretSelectPosition = m_stringLength2
		    this.m_CaretSelectPosition = 0
		endif
        

		this.UpdateLabel()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void SetCaretPosition(System.Int32 position)
		ulong local2 = 0
		System.String m_Text = this.m_Text
		System.Int32 m_stringLength = m_Text.m_stringLength

		if (position > m_stringLength)
		    position = m_stringLength
		endif
        
		this.m_CaretPosition = position
		System.String m_Text2 = this.m_Text
		System.Int32 m_stringLength2 = m_Text2.m_stringLength

		if (position <= m_stringLength2)
            goto INSN_18286D8F5
        endif
		this.m_CaretPosition = m_stringLength2
		this.m_CaretPosition = local2

		INSN_18286D8F5:
		this.m_CaretSelectPosition = position
		System.String m_Text3 = this.m_Text
		System.Int32 m_stringLength3 = m_Text3.m_stringLength

		if (position <= m_stringLength3)
            goto INSN_18286D92C
        endif
		this.m_CaretSelectPosition = m_stringLength3
		return
		this.m_CaretSelectPosition = local2

		INSN_18286D92C:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	System.Void DeleteTextAtEnd(System.Int32 length)
		System.IntPtr m_CachedPtr = this.m_CachedPtr

		if (length > m_CachedPtr)
		endif
        

		if (length <= 0)
            goto INSN_1828694C9
        endif
		ulong local3 = 0
		m_CachedPtr -= length
		this.m_CaretPosition = m_CachedPtr
		System.IntPtr m_CachedPtr2 = this.m_CachedPtr

		if (m_CachedPtr <= m_CachedPtr2)
            goto INSN_182869228
        endif
		this.m_CaretPosition = m_CachedPtr2
		this.m_CaretPosition = local3

		INSN_182869228:
		  = m_CachedPtr.
		this.m_CaretSelectPosition = this
		  = m_CachedPtr.

		if (this <= m_CachedPtr2)
            goto INSN_182869269
        endif
		this.m_CaretSelectPosition = m_CachedPtr2
		this.m_CaretSelectPosition = local3

		INSN_182869269:
		ulong local6 = 0

		System.String compositionString = UnityEngine.Input.compositionString
		ulong local9 = 0
		System.Int32 m_CaretSelectPosition = this.m_CaretSelectPosition

		System.String compositionString2 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength = compositionString2.m_stringLength
		m_stringLength += m_CaretSelectPosition
		System.Int32 m_CaretSelectPosition2 = this.m_CaretSelectPosition
		ulong local14 = 0

		System.String compositionString3 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength2 = compositionString3.m_stringLength
		m_stringLength2 += m_CaretSelectPosition2
		ulong local18 = 0

		System.String string = local14.Substring(local18, m_stringLength2) //(Int32 startIndex, Int32 length)
		ulong local20 = 0

		System.String compositionString4 = UnityEngine.Input.compositionString
		  = local20.
		ulong local24 = 0
		System.Int32 m_CaretPosition = this.m_CaretPosition

		System.String compositionString5 = UnityEngine.Input.compositionString
		m_CaretSelectPosition2 -= m_CaretPosition
		m_stringLength2 = m_CaretSelectPosition2

		System.String string2 = local24.Substring(local18, m_stringLength2) //(Int32 startIndex, Int32 length)

		System.String string3 = System.String.Concat(string, string2) //(String str0, String str1)
		this.m_Text = string3
		System.Int32 m_CaretSelectPosition3 = this.m_CaretSelectPosition
		ulong local32 = 0

		System.String compositionString6 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength3 = compositionString6.m_stringLength
		m_stringLength3 += m_CaretSelectPosition3
		this.m_CaretPosition = m_stringLength3
		System.Int32 m_stringLength4 = compositionString6.m_stringLength

		if (m_stringLength3 <= m_stringLength4)
            goto INSN_1828694BF
        endif
		this.m_CaretPosition = m_stringLength4
		this.m_CaretPosition = 0
		System.Int32 m_CaretPosition2 = this.m_CaretPosition
		ulong local37 = 0

		System.String compositionString7 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength5 = compositionString7.m_stringLength
		m_stringLength5 += m_CaretPosition2
		ulong local41 = 0

		System.String string4 = m_CaretSelectPosition3.Substring(local41, m_stringLength5) //(Int32 startIndex, Int32 length)
		ulong local43 = 0

		System.String compositionString8 = UnityEngine.Input.compositionString
		  = local43.
		ulong local47 = 0
		System.Int32 m_CaretSelectPosition4 = this.m_CaretSelectPosition

		System.String compositionString9 = UnityEngine.Input.compositionString
		m_CaretPosition2 -= m_CaretSelectPosition4
		m_stringLength5 = m_CaretPosition2

		System.String string5 = m_CaretSelectPosition3.Substring(local41, m_stringLength5) //(Int32 startIndex, Int32 length)

		System.String string6 = System.String.Concat(string4, string5) //(String str0, String str1)
		this.m_Text = string6
		System.Int32 m_CaretPosition3 = this.m_CaretPosition
		ulong local55 = 0

		System.String compositionString10 = UnityEngine.Input.compositionString
		System.Int32 m_stringLength6 = compositionString10.m_stringLength
		m_stringLength6 += m_CaretPosition3
		this.m_CaretSelectPosition = m_stringLength6
		System.Int32 m_stringLength7 = compositionString10.m_stringLength

		if (m_stringLength6 <= m_stringLength7)
            goto INSN_1828694BF
        endif
		this.m_CaretSelectPosition = m_stringLength7
		this.m_CaretSelectPosition = 0

		INSN_1828694BF:

		this.UpdateLabel()

		INSN_1828694C9:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	static System.Void .cctor()
		System.Char[] local0 = new System.Char[3]

		local0 = new System.Char[] {32, 46, 44}
		Engine.Console.Unity.UIHelper.ConsoleInputField.kSeparators = local0



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.UIHelper.ConsoleInputField
	UnityEngine.Transform UnityEngine.UI.ICanvasElement.get_transform()

		UnityEngine.Transform transform = base.transform
		return transform


