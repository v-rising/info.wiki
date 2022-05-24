Type: ConsoleUI_Unity


	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	static Engine.Console.Unity.ConsoleUI_Unity CreateConsoleInstance(UnityEngine.Font font)

		UnityEngine.Object object = UnityEngine.Resources.Load("ConsoleUI") //(String path)

		UnityEngine.Object object2 = UnityEngine.Object.Instantiate(object) //(Object original)
		ulong local5 = 0

		if (object2 != 0)
		endif
        

		UnityEngine.Object.DontDestroyOnLoad(local5) //(Object target)

		Engine.Console.Unity.ConsoleUI_Unity component = local5.GetComponent<Engine.Console.Unity.ConsoleUI_Unity>()
		Engine.Console.Unity.UIHelper.ConsoleInputField inputBox = component.InputBox
		UnityEngine.UI.Text m_TextComponent = inputBox.m_TextComponent

		m_TextComponent.font = font
		UnityEngine.UI.Text consoleTextLabel = component.ConsoleTextLabel

		consoleTextLabel.font = font
		UnityEngine.UI.Text suggestionBoxParent = component.SuggestionBoxParent

		suggestionBoxParent.font = font
		UnityEngine.UI.Text suggestionText = component.SuggestionText

		suggestionText.font = font
		UnityEngine.UI.Text descriptionText = component.DescriptionText

		descriptionText.font = font
		return component
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void add_TryCommand(System.Action`2<System.String,System.Boolean> value)
		System.Action`2<System.String,System.Boolean> tryCommand = this.TryCommand

		System.Delegate delegate = System.Delegate.Combine(tryCommand, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18287FD63
            endif
		endif
        

		if (delegate == tryCommand)
		    return

		    INSN_18287FD63:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void remove_TryCommand(System.Action`2<System.String,System.Boolean> value)
		System.Action`2<System.String,System.Boolean> tryCommand = this.TryCommand

		System.Delegate delegate = System.Delegate.Remove(tryCommand, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18287FE23
            endif
		endif
        

		if (delegate == tryCommand)
		    return

		    INSN_18287FE23:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	Engine.Console.GameEngineImplementation.MatchingSuggestion get_CurrentSuggestion()
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper = this._ConsoleUIHelper
		Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion = _ConsoleUIHelper._CurrentSuggestion
		return _CurrentSuggestion
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Boolean get_Visible()
		System.Boolean Visible = this.<Visible>k__BackingField
		return Visible



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void set_Visible(System.Boolean value)
		this.<Visible>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void Start()
		this._CurrentConsoleText = ""
		UnityEngine.Canvas uICanvas = this.UICanvas
		this.<Visible>k__BackingField = False
		ulong local3 = 0

		uICanvas.enabled = local3
		Engine.Console.Unity.UIHelper.ConsoleInputField inputBox = this.InputBox
		System.Collections.Generic.List`1<System.Char> blockedChars = inputBox.BlockedChars

		blockedChars.Add({'167' (constant value of type System.Char)}) //(T item)
		Engine.Console.Unity.UIHelper.ConsoleInputField inputBox2 = this.InputBox
		System.Collections.Generic.List`1<System.Char> blockedChars2 = inputBox2.BlockedChars

		blockedChars2.Add({'96' (constant value of type System.Char)}) //(T item)
		Engine.Console.Unity.UIHelper.ConsoleInputField inputBox3 = this.InputBox
		System.Collections.Generic.List`1<System.Char> blockedChars3 = inputBox3.BlockedChars

		blockedChars3.Add({'10' (constant value of type System.Char)}) //(T item)
		Engine.Console.Unity.UIHelper.ConsoleInputField inputBox4 = this.InputBox
		System.Collections.Generic.List`1<System.Char> blockedChars4 = inputBox4.BlockedChars

		blockedChars4.Add({'13' (constant value of type System.Char)}) //(T item)
		Engine.Console.Unity.UIHelper.ConsoleInputField inputBox5 = this.InputBox
		System.Collections.Generic.List`1<System.Char> blockedChars5 = inputBox5.BlockedChars

		blockedChars5.Add({'178' (constant value of type System.Char)}) //(T item)
		Engine.Console.Unity.UIHelper.ConsoleInputField inputBox6 = this.InputBox
		System.Collections.Generic.List`1<System.Char> blockedChars6 = inputBox6.BlockedChars

		blockedChars6.Add({'32' (constant value of type System.Char)}) //(T item)
		Engine.Console.GameEngineImplementation.ConsoleUIHelper consoleUIHelper = new Engine.Console.GameEngineImplementation.ConsoleUIHelper()
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> list = new System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion>()

		list..ctor()
		consoleUIHelper._ConsoleSuggestions = list
		consoleUIHelper._WrittenText = ""
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		consoleUIHelper._TypedCommands = list2

		consoleUIHelper..ctor()

		consoleUIHelper.LoadHistory()
		this._ConsoleUIHelper = consoleUIHelper
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper = this._ConsoleUIHelper
		System.Action`2<System.String,System.Boolean> action = new System.Action`2<System.String,System.Boolean>()

		action..ctor(this, {'_ConsoleUIHelper_RunCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Action`2<System.String,System.Boolean> runCommand = _ConsoleUIHelper.RunCommand

		System.Delegate delegate = System.Delegate.Combine(runCommand, action) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18287DBCC
            endif
		endif
        

		if (delegate == runCommand)
		    Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper2 = this._ConsoleUIHelper
		    System.Action action2 = new System.Action()

		    action2..ctor(this, {'_ConsoleUIHelper_SuggestionChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Action suggestionChanged = _ConsoleUIHelper2.SuggestionChanged

		    System.Delegate delegate2 = System.Delegate.Combine(suggestionChanged, action2) //(Delegate a, Delegate b)

		    if (delegate2 == 0)
                goto INSN_18287DADF
            endif

		    if (delegate2 == 0)
                goto INSN_18287DBC0
            endif

		    INSN_18287DADF:

		    if (delegate2 != suggestionChanged)
                goto INSN_18287DAB0
            endif
		    Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper3 = this._ConsoleUIHelper
		    System.Action`1<Engine.Console.GameEngineImplementation.CaretAction> action3 = new System.Action`1<Engine.Console.GameEngineImplementation.CaretAction>()

		    action3..ctor(this, {'_ConsoleUIHelper_TextChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Action`1<Engine.Console.GameEngineImplementation.CaretAction> textChanged = _ConsoleUIHelper3.TextChanged

		    System.Delegate delegate3 = System.Delegate.Combine(textChanged, action3) //(Delegate a, Delegate b)

		    if (delegate3 == 0)
                goto INSN_18287DB7B
            endif

		    if (delegate3 == 0)
                goto INSN_18287DBB4
            endif

		    INSN_18287DB7B:

		    if (delegate3 != textChanged)
                goto INSN_18287DB50
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_18287DBCC:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void InitializeFont(UnityEngine.Font font)
		Engine.Console.Unity.UIHelper.ConsoleInputField inputBox = this.InputBox
		UnityEngine.UI.Text m_TextComponent = inputBox.m_TextComponent

		m_TextComponent.font = font
		UnityEngine.UI.Text consoleTextLabel = this.ConsoleTextLabel

		consoleTextLabel.font = font
		UnityEngine.UI.Text suggestionBoxParent = this.SuggestionBoxParent

		suggestionBoxParent.font = font
		UnityEngine.UI.Text suggestionText = this.SuggestionText

		suggestionText.font = font
		UnityEngine.UI.Text descriptionText = this.DescriptionText

		descriptionText.font = font
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void Engine.Console.IConsoleUI.ClearConsole()
		System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage> _Messages = this._Messages
		this._UnwrittenMessages = 0

		_Messages.Clear()

		this.UpdateText("") //(String newText)
		UnityEngine.UI.Scrollbar scrollBar = this.ScrollBar
		ulong local5 = 0

		scrollBar.value = local5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void Update()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField

		if (UI._EnableKeybindingUpdates != local2)

		    if (this.ManualVisibilityHandling == local2)
		        ulong local4 = 0

		        System.String inputString = UnityEngine.Input.inputString

		        if (inputString != 0)
                    goto INSN_18287F48C
                endif
		        ulong local6 = 0
		        this._ConsoleKeyWasPressed = local6
		    endif
            
		    Engine.Console.PublicInterface.ConsoleUIHandler UI2 = Engine.Console.StunConsole.<UI>k__BackingField

		    if (UI2._IsVisible != local2)
                goto INSN_18287F663
            endif
		    ulong local9 = 0
		    Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField

		    ..ctor()

		    [instruction error - managed method being called is null]
		    System.String ConsoleDataFolder = Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_18287F62C
            endif

		    [instruction error - managed method being called is null]
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != ConsoleKeybinding_Unity)
                goto INSN_18287F5D7
            endif

		    INSN_18287F48C:
		    ulong local18 = 0

		    System.String inputString2 = UnityEngine.Input.inputString

		    System.Boolean boolean2 = inputString2.Contains("§") //(String value)

		    if (boolean2 != False)
                goto INSN_18287F508
            endif
		    ulong local22 = 0

		    System.String inputString3 = UnityEngine.Input.inputString

		    System.Boolean boolean3 = inputString3.Contains("`") //(String value)

		    if (boolean3 != False)
                goto INSN_18287F508
            endif
		    ulong local26 = 0

		    System.String inputString4 = UnityEngine.Input.inputString
		    ulong local28 = 0

		    System.Boolean boolean4 = inputString4.Contains("²") //(String value)

		    if (boolean4 != False)

		        INSN_18287F508:

		        if (this._ConsoleKeyWasPressed == local2)
		              = boolean4.
		            System.Boolean local32 =  == 0
		              = boolean4.
		              = boolean4.

		            if (local28 == 0)
                        goto INSN_18287F5B5
                    endif
		            boolean4. = local32

		            if ( == 0)
                        goto INSN_18287F5A9
                    endif

		            INSN_18287F5A9:

		            INSN_18287F5B5:
		            boolean4. = local2

		            if ( == null)
                        goto INSN_18287F5CF
                    endif
		              = boolean4.

		            if (4 == 0)
                        goto INSN_18287F5CF
                    endif
		            ulong local33 = 0

		            [instruction error - managed method being called is null]

		            INSN_18287F5CF:

		            INSN_18287F5D7:
		            ulong local34 = 0

		            if (local28 == 0)
                        goto INSN_18287FAA0
                    endif
		              = local33.
		            //UNKNOWN CLASS OFFSET READ HERE

		            if ( != local33)
                        goto INSN_18287F60C
                    endif

		            INSN_18287F60C:
		            ulong local35 = 0

		            if (local28 == 0)
                        goto INSN_18287FA98
                    endif

		            local28.CheckIfPressed()

		            INSN_18287F62C:

		            [instruction error - managed method being called is null]

		            if (local37 != 0)
                        goto INSN_18287FAAE
                    endif
		        endif
                
		        UnityEngine.CanvasGroup canvasGroup = this.CanvasGroup

		        System.Boolean interactable = canvasGroup.interactable
		        Engine.Console.PublicInterface.ConsoleUIHandler UI3 = Engine.Console.StunConsole.<UI>k__BackingField

		        if (interactable == UI3._IsVisible)
                    goto INSN_18287F78C
                endif
		        UnityEngine.CanvasGroup canvasGroup2 = this.CanvasGroup
		        Engine.Console.PublicInterface.ConsoleUIHandler UI4 = Engine.Console.StunConsole.<UI>k__BackingField
		        System.Boolean _IsVisible = UI4._IsVisible

		        canvasGroup2.interactable = _IsVisible

		        INSN_18287F78C:

		        if (this.<Visible>k__BackingField == False)
                    goto INSN_18287FA4D
                endif
		        ulong local48 = 0

		        UnityEngine.EventSystems.EventSystem current = UnityEngine.EventSystems.EventSystem.current
		        ulong local51 = 0

		        System.Boolean boolean5 = UnityEngine.Object.op_Equality(current, local51) //(Object x, Object y)

		        if (boolean5 == False)
                    goto INSN_18287F85B
                endif

		        UnityEngine.Object object = UnityEngine.Resources.Load("EventSystem") //(String path)

		        UnityEngine.Object object2 = UnityEngine.Object.Instantiate(object) //(Object original)

		        object2.name = "UnityEventSystem (needed for Console)"

		        INSN_18287F85B:
		        Engine.Console.Unity.UIHelper.ConsoleInputField inputBox = this.InputBox

		        if (inputBox.m_AllowInput != False)
                    goto INSN_18287F916
                endif
		        ulong local59 = 0

		        UnityEngine.EventSystems.EventSystem current2 = UnityEngine.EventSystems.EventSystem.current
		        Engine.Console.Unity.UIHelper.ConsoleInputField inputBox2 = this.InputBox

		        UnityEngine.GameObject gameObject = inputBox2.gameObject
		        ulong local65 = 0

		        current2.SetSelectedGameObject(gameObject, local65) //(GameObject selected, BaseEventData pointer)
		        Engine.Console.Unity.UIHelper.ConsoleInputField inputBox3 = this.InputBox
		        ulong local67 = 0

		        UnityEngine.EventSystems.EventSystem current3 = UnityEngine.EventSystems.EventSystem.current
		        UnityEngine.EventSystems.PointerEventData pointerEventData = new UnityEngine.EventSystems.PointerEventData()

		        pointerEventData..ctor(current3) //(EventSystem eventSystem)

		        inputBox3.OnPointerClick(pointerEventData) //(PointerEventData eventData)

		        INSN_18287F916:

		        this.UpdateInput()
		        UnityEngine.GameObject suggestionPanel = this.SuggestionPanel
		        Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper = this._ConsoleUIHelper

		        if (_ConsoleUIHelper._ShowSuggestionBox == False)
                    goto INSN_18287F973
                endif
		        System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions = _ConsoleUIHelper._ConsoleSuggestions

		        if (_ConsoleSuggestions == 0)
                    goto INSN_18287F973
                endif

		        System.Int32 int32 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions) //(IEnumerable`1 source)
		        System.Boolean local76 = int32 <= 1

		        INSN_18287F973:
		        ulong local77 = 0

		        suggestionPanel.SetActive(local77) //(Boolean value)
		        System.Single _DequeueRowTimer = this._DequeueRowTimer
		        ulong local80 = 0

		        if (_DequeueRowTimer <= local80)
                    goto INSN_18287F9AC
                endif
		        ulong local81 = 0

		        System.Single unscaledDeltaTime = UnityEngine.Time.unscaledDeltaTime
		        this._DequeueRowTimer = _DequeueRowTimer

		        INSN_18287F9AC:
		        System.Single _MoveSuggestionTimer = this._MoveSuggestionTimer

		        if (_MoveSuggestionTimer <= local80)
                    goto INSN_18287F9CC
                endif
		        ulong local84 = 0

		        System.Single unscaledDeltaTime2 = UnityEngine.Time.unscaledDeltaTime
		        this._MoveSuggestionTimer = _MoveSuggestionTimer

		        INSN_18287F9CC:

		        if (this._UnwrittenMessages <= 0)
                    goto INSN_18287FA4D
                endif
		        System.String _CurrentConsoleText = this._CurrentConsoleText

		        System.String string = this.DequeueAndGetRow()

		        [instruction error - managed method being called is null]

		        if ("
                " != 0)
                    goto INSN_18287FA36
                endif

		        System.String string2 = System.String.Concat(_CurrentConsoleText, "
                ", string) //(String str0, String str1, String str2)

		        INSN_18287FA36:

		        this.UpdateText(string2) //(String newText)

		        INSN_18287FA4D:
		        return
		        throw new System.NullReferenceException()

		        INSN_18287FAA0:
		        throw new System.NullReferenceException()

		        INSN_18287FAAE:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void UpdateInput()
		System.Int64 local2 = 306

		[instruction error - managed method being called is null]

		if (" " != 0)
		else
		    System.Int64 local5 = 305

		    [instruction error - managed method being called is null]
		endif
        
		System.Int32 9 = 9

		System.Boolean keyDownInt = UnityEngine.Input.GetKeyDownInt(9) //(KeyCode key)
		System.Int32 32 = 32

		System.Boolean keyDownInt2 = UnityEngine.Input.GetKeyDownInt(32) //(KeyCode key)
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper = this._ConsoleUIHelper
		System.String _WrittenText = _ConsoleUIHelper._WrittenText
		System.Func`2<System.Char,System.Boolean> <>9__38_0 = Engine.Console.Unity.ConsoleUI_Unity/<>c.<>9__38_0

		if (<>9__38_0 != 0)
            goto INSN_18287E4CE
        endif
		Engine.Console.Unity.ConsoleUI_Unity/<>c <>c = Engine.Console.Unity.ConsoleUI_Unity/<>c.<>9
		System.Func`2<System.Char,System.Boolean> func = new System.Func`2<System.Char,System.Boolean>()

		func..ctor(<>c, {'<UpdateInput>b__38_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		Engine.Console.Unity.ConsoleUI_Unity/<>c.<>9 = func

		INSN_18287E4CE:

		System.Int32 int32 = System.Linq.Enumerable.Count<System.Char>(_WrittenText, func) //(IEnumerable`1 source, Func`2 predicate)
		int32 += 1

		if (keyDownInt2 == False)
            goto INSN_18287E591
        endif

		if (" " != 0)
            goto INSN_18287E596
        endif

		if (int32 != 0)
            goto INSN_18287E522
        endif
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper2 = this._ConsoleUIHelper

		if (_ConsoleUIHelper2._CurrentSuggestion != 0)
            goto INSN_18287E5F0
        endif

		INSN_18287E522:
		Engine.Console.Unity.UIHelper.ConsoleInputField inputBox = this.InputBox
		ulong local18 = 0

		System.Char chars = .Chars

		inputBox.Insert(chars) //(Char c)
		local18 += 1
		endwhile
    

		inputBox.UpdateLabel()
		return

		INSN_18287E591:

		if (constant43 == 0)
        goto INSN_18287E5F0
    endif

		INSN_18287E596:
		System.Int64 local24 = 278

		[instruction error - managed method being called is null]

		if (local18 == 0)
        goto INSN_18287E5C3
    endif

		local24.value = 1

		INSN_18287E5C3:

		if (constant43 == 0)
        goto INSN_18287E5F0
    endif
		System.Int64 local27 = 279

		[instruction error - managed method being called is null]

		if (local18 == 0)
        goto INSN_18287E5F0
    endif
		ulong local29 = 0

		local27.value = local29

		INSN_18287E5F0:
		ulong local30 = 0
		System.Int32 1 = 1

		if (keyDownInt != False)
        goto INSN_18287E628
    endif

		if (keyDownInt2 != constant43)
        goto INSN_18287E628
    endif

		if (constant42 == 0)
        goto INSN_18287E60A
    endif

		INSN_18287E60A:

		if (local30 == keyDownInt2)
        goto INSN_18287E62B
    endif

		INSN_18287E628:

		INSN_18287E62B:

		if (1 != null)
        goto INSN_18287E696
    endif

		if (" " != 0)
        goto INSN_18287E66A
    endif

		INSN_18287E66A:

		System.String string = System.String.Concat(" ", " ") //(String str0, String str1)
		System.Int64 local33 = 1

		.SetWrittenText(string, local30, local33) //(String text, CaretAction reason, Boolean getSuggestion)

		INSN_18287E696:
		ulong local34 = 0
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		if (string == 0)
        goto INSN_18287E6D1
    endif
		ulong local35 = 0
		ulong local36 = 0

		.SetWrittenText(local34, local36, local35) //(String text, CaretAction reason, Boolean getSuggestion)

		INSN_18287E6D1:

		if (Count == 0)
        goto INSN_18287E71F
    endif

		System.Int32 int322 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>()
		System.Boolean local38 = int322 <= 1

		INSN_18287E71F:
		ulong local39 = 0
		System.Int64 local40 = 273
		System.UInt32 local42 = local40 + 1

		System.Int32 int323 = .TryMoveSuggestion()

		if (local39 != 0)
        goto INSN_18287E851
    endif

		if (int323 == 0)
        goto INSN_18287E874
    endif

		if ( == local30)
        goto INSN_18287E874
    endif
		  = local39.

		if (int323 >= "")
        goto INSN_18287E7F4
    endif
		ulong local44 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local39.

		.SetWrittenText()

		INSN_18287E7F4:
		ulong local47 = 0
		ulong local48 = 0

		.SetWrittenText("", local48, local47) //(String text, CaretAction reason, Boolean getSuggestion)

		if ( > local30)
        goto INSN_18287E834
    endif
		ulong local49 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18287E834:
		  = local39.
		ulong local50 = 0
		ulong local51 = 0

		.SetWrittenText("", local51, local50) //(String text, CaretAction reason, Boolean getSuggestion)

		INSN_18287E851:

		if (int323 == 0)
        goto INSN_18287E874
    endif
		 += int323

		.SetSuggestionIndex()

		INSN_18287E874:
		System.Int32 13 = 13

		System.Boolean keyDownInt3 = UnityEngine.Input.GetKeyDownInt(13) //(KeyCode key)

		if (keyDownInt3 != False)
        goto INSN_18287E896
    endif
		System.Int64 local56 = 271

		[instruction error - managed method being called is null]

		if (keyDownInt3 == False)
        goto INSN_18287E573
    endif

		INSN_18287E896:

		System.Boolean boolean = System.String.op_Inequality("", "") //(String a, String b)

		if (boolean == False)
        goto INSN_18287E9AB
    endif

		if ("" == 0)
        goto INSN_18287E947
    endif
		ulong local59 = 0

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty("") //(String value)

		if (isNullOrEmpty != False)
        goto INSN_18287E947
    endif
		  = local59.

		System.String string2 = System.String.Concat(local39, local59) //(String str0, String str1)

		INSN_18287E947:

		System.Boolean boolean2 = local39.Remove(string2) //(T item)

		local39.Add(string2) //(T item)

		.SaveHistory()
		  = boolean2.

		if (" " == 0)
        goto INSN_18287E9AB
    endif
		System.Int64 local65 = 1

		.Invoke(string2, local65) //(T1 arg1, T2 arg2)

		INSN_18287E9AB:
		System.Int64 local66 = 1
		ulong local67 = 0

		.SetWrittenText("", local67, local66) //(String text, CaretAction reason, Boolean getSuggestion)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Int32 TryMoveSuggestion(UnityEngine.KeyCode upKeyCode, UnityEngine.KeyCode downKeyCode)
		System.Int32 local3 = upKeyCode.value__
		System.Int32 local5 = downKeyCode.value__

		[instruction error - managed method being called is null]

		if ( == 0)
		    local3 = local5

		    [instruction error - managed method being called is null]

		    if ( == 0)
		        this._MoveSuggestionTimer = 0
		        ulong local7 = 0
		        return local7
		    endif
            
		    ulong local8 = 0

		    if (local8 >= this._MoveSuggestionTimer)
                goto INSN_18287E19B
            endif
		    ulong local9 = 0
		    return local9

		    INSN_18287E19B:

		    [instruction error - managed method being called is null]

		    if (local9 != 0)
                goto INSN_18287E1BF
            endif

		    [instruction error - managed method being called is null]

		    if (local9 != 0)
                goto INSN_18287E1BF
            endif

		    INSN_18287E1BF:

		    [instruction error - managed method being called is null]
		    return -1



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void WriteFormattedConsoleLine(System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk> text)

		System.String string = this.ConvertToRichText(text) //(IEnumerable`1 text)
		Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage consoleMessage = new Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage()

		consoleMessage..ctor(string) //(String formattedText)
		System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage> _Messages = this._Messages

		_Messages.Add(consoleMessage) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void TryDequeueTextRow()

		if (this._UnwrittenMessages > 0)
		    ulong local1 = 0
		    System.String _CurrentConsoleText = this._CurrentConsoleText

		    System.String string = this.DequeueAndGetRow()

		    System.String string2 = this.AddRow(_CurrentConsoleText, string) //(String baseText, String rowToAdd)

		    this.UpdateText(string2) //(String newText)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void UpdateText(System.String newText)

		System.String string = this.TrimTooLongText(newText) //(String originalText)
		this._CurrentConsoleText = string
		System.String _CurrentConsoleText = this._CurrentConsoleText
		ulong local5 = 0

		if (_CurrentConsoleText != 0)
		    System.Int32 3 = 3

		    System.Int32 int32 = _CurrentConsoleText.IndexOf("<color", 3) //(String value, StringComparison comparisonType)

		    if (int32 != -1)
		        System.Int32 local8 = int32 + 1
		        local5 += 1

		        System.Int32 int322 = _CurrentConsoleText.IndexOf("<color", local8, 3) //(String value, Int32 startIndex, StringComparison comparisonType)

		        if (int322 == -1)
		        endif
                

		        if (_CurrentConsoleText == 0)
                    goto INSN_18287F0F1
                endif
		        System.Int32 3 = 3

		        System.Int32 int323 = _CurrentConsoleText.IndexOf("</color", 3) //(String value, StringComparison comparisonType)

		        if (int323 == -1)
                    goto INSN_18287F0F1
                endif
		        System.Int32 local12 = int323 + 1
		        local5 += 1

		        System.Int32 int324 = _CurrentConsoleText.IndexOf("</color", local12, 3) //(String value, Int32 startIndex, StringComparison comparisonType)

		        if (int324 != -1)
                    goto INSN_18287F0D0
                endif

		        INSN_18287F0F1:

		        if (local5 <= local5)
                    goto INSN_18287F10F
                endif

		        System.String string2 = System.String.Concat(_CurrentConsoleText, "</color>") //(String str0, String str1)

		        INSN_18287F10F:
		        UnityEngine.UI.Text consoleTextLabel = this.ConsoleTextLabel

		        System.String id = consoleTextLabel.id
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	static System.Int32 CountInstances(System.String str, System.String toMatch)

		if (str != 0)
		    ulong local2 = 0
		    System.Int32 3 = 3

		    System.Int32 int32 = str.IndexOf(toMatch, 3) //(String value, StringComparison comparisonType)

		    if (int32 != -1)
		        System.Int32 local5 = int32 + 1
		        local2 += 1

		        System.Int32 int322 = str.IndexOf(toMatch, local5, 3) //(String value, Int32 startIndex, StringComparison comparisonType)

		        if (int322 == -1)
		        endif
                
		        return local2
		    endif
            
		    ulong local7 = 0
		    return local7



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.String DequeueAndGetRow()
		System.Int32 _UnwrittenMessages = this._UnwrittenMessages

		if (_UnwrittenMessages > 0)
		    System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage> _Messages = this._Messages
		    System.Int32 _size = _Messages._size
		    _size -= _UnwrittenMessages
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _Messages._items
		    T t = _items[_size]
		    this._DequeueRowTimer = 0.01

		    System.String string = t.WriteUnwrittenRow()
		      = .

		    if ( == 0)
		    endif
            
		    return string
		endif
        
		return ""
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void DequeueAllRows()
		System.Int32 _UnwrittenMessages = this._UnwrittenMessages

		if (_UnwrittenMessages != 0)
		    System.String _CurrentConsoleText = this._CurrentConsoleText

		    if (_UnwrittenMessages > 150)
		        System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage> _Messages = this._Messages
		        System.Int32 _size = _Messages._size

		        _Messages.RemoveAt(_size) //(Int32 index)
		        System.Int32 _UnwrittenMessages2 = this._UnwrittenMessages
		    endif
            

		    if (_UnwrittenMessages <= 0)
                goto INSN_18287CB93
            endif
		    System.Int32 _UnwrittenMessages3 = this._UnwrittenMessages

		    if (_UnwrittenMessages3 > 0)
		        System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage> _Messages2 = this._Messages
		        System.Int32 _size2 = _Messages2._size
		        _size2 -= _UnwrittenMessages3
		        ulong local10 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _Messages2._items
		        T t = _items[_size2]
		        this._DequeueRowTimer = 0.01

		        System.String string = t.WriteUnwrittenRow()
		          = .

		        if ( != 0)
                    goto INSN_18287CB3E
                endif
		    else
		    endif
            

		    System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_CurrentConsoleText) //(String value)

		    if (isNullOrEmpty != False)
                goto INSN_18287CB82
            endif

		    System.String string2 = System.String.Concat(_CurrentConsoleText, "
            ", "") //(String str0, String str1, String str2)

		    INSN_18287CB82:
		    System.Int32 _UnwrittenMessages4 = this._UnwrittenMessages
		endwhile
        
		goto INSN_18287CACB
        

		this.UpdateText("") //(String newText)

		if ( <= _UnwrittenMessages)
            goto INSN_18287CD57
        endif
		System.Int64 local21 = 5
		System.String[] local22 = new System.String[5]

		if ("^y" == 0)
            goto INSN_18287CBF7
        endif

		if ("^y" == 0)
            goto INSN_18287CD72
        endif

		INSN_18287CBF7:
		local22[0] = "^y"

		System.String string3 = .ToString()

		if (string3 == 0)
            goto INSN_18287CC3C
        endif

		if (string3 == 0)
            goto INSN_18287CD92
        endif

		INSN_18287CC3C:
		local22[1] = string3

		if (" messages written since last time console was opened, only printing the " == 0)
            goto INSN_18287CC80
        endif

		if (" messages written since last time console was opened, only printing the " == 0)
            goto INSN_18287CDB2
        endif

		INSN_18287CC80:
		local22[2] = " messages written since last time console was opened, only printing the "

		System.String string4 = .ToString()

		if (string4 == 0)
            goto INSN_18287CCC5
        endif

		if (string4 == 0)
            goto INSN_18287CDD2
        endif

		INSN_18287CCC5:
		local22[3] = string4

		if (" latest." == 0)
            goto INSN_18287CD09
        endif

		if (" latest." == 0)
            goto INSN_18287CDF2
        endif

		INSN_18287CD09:
		local22[4] = " latest."

		System.String string5 = System.String.Concat(local22) //(String[] values)

		Engine.Console.StunConsole.Write(string5) //(String message)

		INSN_18287CD57:
		endif
    
		return
		throw new System.NullReferenceException()

		INSN_18287CD72:

		INSN_18287CD92:

		INSN_18287CDB2:

		INSN_18287CDD2:

		INSN_18287CDF2:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.String AddRow(System.String baseText, System.String rowToAdd)

		[instruction error - managed method being called is null]

		if ("
        " == 0)

		    System.String string = System.String.Concat(baseText, "
            ", rowToAdd) //(String str0, String str1, String str2)
		    return string
		endif
        
		return rowToAdd



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.String TrimTooLongText(System.String originalText)
		ulong local3 = 0
		ulong local4 = 0

		if (originalText != 0)

		    if (originalText.m_stringLength > 0x2710)
		        System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage> _Messages = this._Messages
		        System.Int32 _size = _Messages._size
		        System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage> _Messages2 = this._Messages
		        System.Int32 _size2 = _Messages2._size

		        if (local4 < _size2)
		            _size2 -= local4
		            System.Int32 local9 = _size2 - 1
		            ulong local10 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            local9 = _size2
		              = originalText.

		            System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		            System.Boolean boolean = .MoveNext()

		            if (boolean != False)
		            endif
                    
		            local4 += 1

		            .Dispose()

		            if (constant30 != 0)
                        goto INSN_18287E06B
                    endif

		            if (local4 == 0)
                        goto INSN_18287DE4D
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_18287DE4D:
		            local4 += 1
		        endif
                
		        System.Int32 1 = 1

		        System.Int32 int32 = UnityEngine.Mathf.Max(1, _size) //(Int32 a, Int32 b)
		        System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage> _Messages3 = this._Messages
		        System.Int32 _size3 = _Messages3._size
		        _size3 -= int32

		        if (_size3 <= 0)
                    goto INSN_18287DEC2
                endif
		        ulong local21 = 0
		        System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage> _Messages4 = this._Messages
		        ulong local23 = 0

		        _Messages4.RemoveAt(local23) //(Int32 index)
		        local21 += 1
		        System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage> _Messages5 = this._Messages

		        INSN_18287DEC2:
		        System.Int32 _size4 = _Messages5._size

		        if (this._UnwrittenMessages <= _size4)
                    goto INSN_18287DEDC
                endif
		        this._UnwrittenMessages = _size4

		        INSN_18287DEDC:

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 == False)
                    goto INSN_18287E016
                endif
		          = local3.

		        System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_18287DFA5
                endif

		        System.String string = this.AddRow("", local3) //(String baseText, String rowToAdd)

		        INSN_18287DFA5:
		        local4 += 1

		        .Dispose()

		        if (constant60 != 0)
                    goto INSN_18287E08E
                endif

		        if (local4 == 0)
                    goto INSN_18287DF12
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 334)
                    goto INSN_18287DF12
                endif

		        INSN_18287E016:

		        .Dispose()

		        if (constant67 != 0)
                    goto INSN_18287E0A3
                endif
		    endif
            
		else
		endif
        
		return ""
		throw new System.NullReferenceException()

		INSN_18287E06B:

		INSN_18287E08E:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18287E0A3:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void InputBox_ValueChanged()

		if (this._ManualTextEdit == False)
		    Engine.Console.Unity.UIHelper.ConsoleInputField inputBox = this.InputBox
		    Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper = this._ConsoleUIHelper
		    System.String _WrittenText = _ConsoleUIHelper._WrittenText
		    System.String m_Text = inputBox.m_Text

		    System.Boolean boolean = System.String.op_Inequality(m_Text, _WrittenText) //(String a, String b)

		    if (boolean != False)
		        Engine.Console.Unity.UIHelper.ConsoleInputField inputBox2 = this.InputBox
		        System.String m_Text2 = inputBox2.m_Text

		        System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(m_Text2) //(String value)

		        if (isNullOrEmpty == False)
		            System.Int32 8 = 8

		            System.Boolean keyInt = UnityEngine.Input.GetKeyInt(8) //(KeyCode key)

		            if (keyInt == False)
		                System.Int32 127 = 127

		                System.Boolean keyInt2 = UnityEngine.Input.GetKeyInt(127) //(KeyCode key)
		                System.Boolean local16 = keyInt2 == False
		            else
		                ulong local17 = 0
		            endif
                    
		            Engine.Console.Unity.UIHelper.ConsoleInputField inputBox3 = this.InputBox
		            Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper2 = this._ConsoleUIHelper
		            System.String m_Text3 = inputBox3.m_Text

		            _ConsoleUIHelper2.SetWrittenText(m_Text3, 1, local17) //(String text, CaretAction reason, Boolean getSuggestion)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void _ConsoleUIHelper_TextChanged(Engine.Console.GameEngineImplementation.CaretAction caretAction)

		this.SetInputBoxValue(caretAction) //(CaretAction caretAction)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void _ConsoleUIHelper_SuggestionChanged()
		System.Int32 1 = 1

		this.SetInputBoxValue(1) //(CaretAction caretAction)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void SetInputBoxValue(Engine.Console.GameEngineImplementation.CaretAction caretAction)
		System.Int32 local2 = caretAction.value__
		this._ManualTextEdit = True
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper = this._ConsoleUIHelper
		Engine.Console.Unity.UIHelper.ConsoleInputField inputBox = this.InputBox
		System.String _WrittenText = _ConsoleUIHelper._WrittenText

		inputBox.text = _WrittenText
		ulong local7 = 0

		if (local2 != 1)

		    if (local2 == 0)
		        Engine.Console.Unity.UIHelper.ConsoleInputField inputBox2 = this.InputBox
		        ulong local10 = 0

		        inputBox2.MoveTextEnd(local10) //(Boolean shift)
		    else
		        Engine.Console.Unity.UIHelper.ConsoleInputField inputBox3 = this.InputBox
		        ulong local13 = 0

		        System.String compositionString = UnityEngine.Input.compositionString
		        Engine.Console.Unity.UIHelper.ConsoleInputField inputBox4 = this.InputBox
		        System.Int32 m_CaretSelectPosition = inputBox4.m_CaretSelectPosition
		        ulong local18 = 0

		        System.String compositionString2 = UnityEngine.Input.compositionString
		        System.Int32 m_stringLength = compositionString2.m_stringLength
		        m_CaretSelectPosition += m_stringLength
		        Engine.Console.Unity.UIHelper.ConsoleInputField inputBox5 = this.InputBox
		        ulong local23 = 0

		        inputBox5.MoveTextEnd(local23) //(Boolean shift)
		        Engine.Console.Unity.UIHelper.ConsoleInputField inputBox6 = this.InputBox
		        inputBox6.m_CaretPosition = local23
		        System.String m_Text = inputBox6.m_Text
		        System.Int32 m_stringLength2 = m_Text.m_stringLength

		        if (local23 > m_stringLength2)
		            inputBox6.m_CaretPosition = m_stringLength2
		            inputBox6.m_CaretPosition = local7
		        endif
                
		        Engine.Console.Unity.UIHelper.ConsoleInputField inputBox7 = this.InputBox
		        inputBox7.m_CaretSelectPosition = m_CaretSelectPosition
		        System.String m_Text2 = inputBox7.m_Text
		        System.Int32 m_stringLength3 = m_Text2.m_stringLength

		        if (m_CaretSelectPosition <= m_stringLength3)
                    goto INSN_18287D2FA
                endif
		        inputBox7.m_CaretSelectPosition = m_stringLength3
		        inputBox7.m_CaretSelectPosition = local7

		        INSN_18287D2FA:
		        Engine.Console.Unity.UIHelper.ConsoleInputField inputBox8 = this.InputBox

		        inputBox8.UpdateLabel()
		    endif
            
		    Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper2 = this._ConsoleUIHelper
		    Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion = _ConsoleUIHelper2._CurrentSuggestion

		    if (_CurrentSuggestion == 0)
                goto INSN_18287D494
            endif
		    System.String _ExtraSuggestionText = _CurrentSuggestion._ExtraSuggestionText

		    [instruction error - managed method being called is null]

		    if (_ConsoleUIHelper2 != 0)
                goto INSN_18287D494
            endif
		    Engine.Console.Unity.UIHelper.ConsoleInputField inputBox9 = this.InputBox
		    ulong local38 = 0

		    System.String compositionString3 = UnityEngine.Input.compositionString
		    Engine.Console.Unity.UIHelper.ConsoleInputField inputBox10 = this.InputBox
		    System.Int32 m_CaretSelectPosition2 = inputBox10.m_CaretSelectPosition
		    ulong local43 = 0

		    System.String compositionString4 = UnityEngine.Input.compositionString
		    System.Int32 m_stringLength4 = compositionString4.m_stringLength
		    m_stringLength4 += m_CaretSelectPosition2

		    if (compositionString4 != m_stringLength4)
                goto INSN_18287D494
            endif
		    Engine.Console.Unity.UIHelper.ConsoleInputField inputBox11 = this.InputBox
		    System.Int32 m_CaretPosition = inputBox11.m_CaretPosition
		    ulong local48 = 0

		    System.String compositionString5 = UnityEngine.Input.compositionString
		    Engine.Console.Unity.UIHelper.ConsoleInputField inputBox12 = this.InputBox
		    System.String m_Text3 = inputBox12.m_Text
		    System.Int32 m_stringLength5 = compositionString5.m_stringLength
		    m_stringLength5 += m_CaretPosition

		    if (m_stringLength5 != m_Text3.m_stringLength)
                goto INSN_18287D494
            endif
		    Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper3 = this._ConsoleUIHelper
		    Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion2 = _ConsoleUIHelper3._CurrentSuggestion
		    System.String _ExtraSuggestionText2 = _CurrentSuggestion2._ExtraSuggestionText
		    ulong local57 = 0

		    inputBox12.MoveTextEnd(local57) //(Boolean shift)
		    System.String m_Text4 = inputBox12.m_Text

		    System.String string = System.String.Concat(m_Text4, _ExtraSuggestionText2) //(String str0, String str1)

		    inputBox12.text = string
		    System.String m_Text5 = inputBox12.m_Text
		    System.Int32 m_stringLength6 = m_Text5.m_stringLength
		    inputBox12.m_CaretSelectPosition = m_stringLength6
		    System.Int32 m_stringLength7 = m_Text5.m_stringLength

		    if (m_stringLength6 <= m_stringLength7)
                goto INSN_18287D48A
            endif
		    inputBox12.m_CaretSelectPosition = m_stringLength7
		    inputBox12.m_CaretSelectPosition = local7

		    INSN_18287D48A:

		    inputBox12.UpdateLabel()

		    INSN_18287D494:
		    this._ManualTextEdit = local7
		    Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper4 = this._ConsoleUIHelper
		    UnityEngine.UI.Text descriptionText = this.DescriptionText

		    System.String activeDescription = _ConsoleUIHelper4.GetActiveDescription()

		    System.String string2 = System.String.Concat("^1", activeDescription) //(String str0, String str1)
		    Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField

		    System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk> list = UI.FormatText(string2, local7) //(String text, String& unformatted)

		    System.String string3 = this.ConvertToRichText(list) //(IEnumerable`1 text)

		    descriptionText.text = string3

		    this.UpdateSuggestionBox()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.String ConvertToRichText(System.String consoleText)
		Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField

		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk> list = UI.FormatText()

		System.String string = this.ConvertToRichText(list) //(IEnumerable`1 text)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.String ConvertToRichText(System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk> text)
		ulong local3 = 0

		if ("" == 0)
            goto INSN_18287C73B
        endif

		if (local3 < "")
		    local3 += local3

		    if ( == IEnumerator`1)
                goto INSN_18287C724
            endif
		    local3 += 1
		endif
        
		  = local3.

		System.String string = this.ColorFormatString()

		System.String string2 = System.String.Concat("", string) //(String str0, String str1)
		endwhile
    
		goto INSN_18287C795
    
		string += string
		string2 += 

		INSN_18287C73B:

		if (local6 == 0)
        goto INSN_18287C773
    endif

		INSN_18287C773:

		if (local14 != 0)
        goto INSN_18287C79B
    endif
		return string2
		throw new System.NullReferenceException()

		INSN_18287C795:
		throw new System.NullReferenceException()

		INSN_18287C79B:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.String ColorFormatString(Engine.Console.GameEngineImplementation.ColorizedTextChunk chunk)
		System.String[] local2 = new System.String[5]

		if ("<color=#" != 0)

		    if ("<color=#" == 0)
                goto INSN_18287C43E
            endif
		endif
        
		local2[0] = "<color=#"

		if ( == 0)
            goto INSN_18287C338
        endif

		if ("<color=#" == 0)
            goto INSN_18287C45E
        endif

		INSN_18287C338:
		local2[1] = 

		if (">" == 0)
            goto INSN_18287C37C
        endif

		if (">" == 0)
            goto INSN_18287C47E
        endif

		INSN_18287C37C:
		local2[2] = ">"

		if (constant30 == 0)
            goto INSN_18287C3C2
        endif

		if (">" == 0)
            goto INSN_18287C49E
        endif

		INSN_18287C3C2:
		local2[3] = constant30

		if ("</color>" == 0)
            goto INSN_18287C406
        endif

		if ("</color>" == 0)
            goto INSN_18287C4BE
        endif

		INSN_18287C406:
		local2[4] = "</color>"

		System.String string = System.String.Concat(local2) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_18287C43E:

		INSN_18287C45E:

		INSN_18287C47E:

		INSN_18287C49E:

		INSN_18287C4BE:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void _ConsoleUIHelper_RunCommand(System.String command, System.Boolean showInConsole)
		System.Action`2<System.String,System.Boolean> tryCommand = this.TryCommand

		if (tryCommand != 0)

		    tryCommand.Invoke(command, showInConsole) //(T1 arg1, T2 arg2)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void Show()

		if (this.<Visible>k__BackingField == False)

		    this.DequeueAllRows()
		endif
        
		UnityEngine.Canvas uICanvas = this.UICanvas
		this.<Visible>k__BackingField = True

		uICanvas.enabled = True
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper = this._ConsoleUIHelper
		System.Collections.Generic.List`1<System.String> _TypedCommands = _ConsoleUIHelper._TypedCommands
		System.Int32 _size = _TypedCommands._size
		_ConsoleUIHelper._TypeCommandPosition = _size
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper2 = this._ConsoleUIHelper
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0

		_ConsoleUIHelper2.SetWrittenText("", local10, local9) //(String text, CaretAction reason, Boolean getSuggestion)
		this._MoveSuggestionTimer = local8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void Hide()
		this.<Visible>k__BackingField = False
		UnityEngine.Canvas uICanvas = this.UICanvas
		ulong local3 = 0

		uICanvas.enabled = local3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void UpdateInformationPanel()
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper = this._ConsoleUIHelper
		UnityEngine.UI.Text descriptionText = this.DescriptionText

		System.String activeDescription = _ConsoleUIHelper.GetActiveDescription()

		System.String string = System.String.Concat("^1", activeDescription) //(String str0, String str1)
		Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField

		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk> list = UI.FormatText()

		System.String string2 = this.ConvertToRichText(list) //(IEnumerable`1 text)

		descriptionText.text = string2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void UpdateSuggestionBox()
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper = this._ConsoleUIHelper
		Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion = _ConsoleUIHelper._CurrentSuggestion

		if (_CurrentSuggestion == 0)
		else

		    System.String baseTextUntilSuggestionStart = _CurrentSuggestion.GetBaseTextUntilSuggestionStart()
		endif
        
		UnityEngine.UI.Text suggestionBoxParent = this.SuggestionBoxParent
		System.Int64 local7 = 32

		System.String string = baseTextUntilSuggestionStart.Replace(local7, null) //(Char oldChar, Char newChar)

		suggestionBoxParent.text = string

		if (baseTextUntilSuggestionStart.m_stringLength != 0)
            goto INSN_18287EB8A
        endif
		UnityEngine.UI.Text suggestionBoxParent2 = this.SuggestionBoxParent

		UnityEngine.RectTransform rectTransform = suggestionBoxParent2.rectTransform

		UnityEngine.UI.LayoutRebuilder.MarkLayoutForRebuild(rectTransform) //(RectTransform rect)

		INSN_18287EB8A:
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper2 = this._ConsoleUIHelper
		ulong local15 = 0
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions = _ConsoleUIHelper2._ConsoleSuggestions

		if (_ConsoleSuggestions != 0)
            goto INSN_18287EBB0
        endif

		INSN_18287EBB0:

		System.Int32 int32 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions) //(IEnumerable`1 source)
		System.Int32 10 = 10

		System.Int32 int322 = UnityEngine.Mathf.Min(10, int32) //(Int32 a, Int32 b)
		int32 = int322
		ulong local22 = 0

		System.Int32 int323 = UnityEngine.Mathf.Max(local22, int32) //(Int32 a, Int32 b)

		if (int32 == 0)
            goto INSN_18287EC5E
        endif
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper3 = this._ConsoleUIHelper
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions2 = _ConsoleUIHelper3._ConsoleSuggestions

		System.Int32 int324 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions2) //(IEnumerable`1 source)

		System.String string2 = .ToString()

		System.String string3 = System.String.Concat(string2, " Suggestions Found
        ") //(String str0, String str1)
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper4 = this._ConsoleUIHelper
		System.Int32 _CurrentSuggestionIndex = _ConsoleUIHelper4._CurrentSuggestionIndex
		_CurrentSuggestionIndex += 18446744073709551607
		ulong local34 = 0

		System.Int32 int325 = UnityEngine.Mathf.Max(local34, _CurrentSuggestionIndex) //(Int32 a, Int32 b)

		INSN_18287EC5E:

		System.String string4 = System.String.Concat("No Suggestions", "<color=black>") //(String str0, String str1)
		ulong local38 = 0
		System.Int64 local39 = 0xFFFFFFFF

		if (int323 <= 0)
            goto INSN_18287EE4A
        endif
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper5 = this._ConsoleUIHelper
		System.Int32 0 = 0
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions3 = _ConsoleUIHelper5._ConsoleSuggestions

		if (_ConsoleSuggestions3 == 0)
            goto INSN_18287ED48
        endif

		System.Int32 int326 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions3) //(IEnumerable`1 source)

		if (int326 <= 0)
            goto INSN_18287ED48
        endif
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions4 = _ConsoleUIHelper5._ConsoleSuggestions

		System.Int32 int327 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions4) //(IEnumerable`1 source)
		 += int327
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions5 = _ConsoleUIHelper5._ConsoleSuggestions

		System.Int32 int328 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions5) //(IEnumerable`1 source)
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions6 = _ConsoleUIHelper5._ConsoleSuggestions

		System.Int32 int329 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions6) //(IEnumerable`1 source)
		 -= int329
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions7 = _ConsoleUIHelper5._ConsoleSuggestions

		System.Int32 int3210 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions7) //(IEnumerable`1 source)

		if (0 >= int3210)
            goto INSN_18287ED20
        endif

		INSN_18287ED48:
		ulong local51 = 0
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper6 = this._ConsoleUIHelper
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions8 = _ConsoleUIHelper6._ConsoleSuggestions

		Engine.Console.GameEngineImplementation.MatchingSuggestion matchingSuggestion = System.Linq.Enumerable.ElementAt<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions8, local51) //(IEnumerable`1 source, Int32 index)
		Engine.Console.GameEngineImplementation.ConsoleUIHelper _ConsoleUIHelper7 = this._ConsoleUIHelper

		if (local51 != _ConsoleUIHelper7._CurrentSuggestionIndex)
            goto INSN_18287EDA0
        endif

		INSN_18287EDA0:
		System.Int32 1 = 1

		System.String string5 = System.String.Concat("</color><color=", "white", ">") //(String str0, String str1, String str2)

		System.String string6 = System.String.Concat("</color><color=", "lime", ">") //(String str0, String str1, String str2)
		ulong local61 = 0

		System.String mergedBaseTextAndSuggestion = matchingSuggestion.GetMergedBaseTextAndSuggestion(local61, string5, string6) //(Boolean includeSuggestionStartOffset, String encloseSuggestionStart, String encloseSuggestionEnd)

		System.String string7 = System.String.Concat(string4, mergedBaseTextAndSuggestion) //(String str0, String str1)
		System.Int32 local65 = int323 - 1

		if (local38 == local65)
            goto INSN_18287EE32
        endif

		System.String string8 = System.String.Concat(string7, "
        ") //(String str0, String str1)

		INSN_18287EE32:

		INSN_18287EE4A:

		System.String string9 = System.String.Concat(string8, "</color>") //(String str0, String str1)
		UnityEngine.UI.Text suggestionText = this.SuggestionText

		suggestionText.text = string9
		UnityEngine.UI.Image selectedSuggestionHighlight = this.SelectedSuggestionHighlight
		System.Boolean local72 = local39 != 0xFFFFFFFF

		selectedSuggestionHighlight.enabled = local72
		UnityEngine.UI.Text suggestionText2 = this.SuggestionText

		System.Int32 fontSize = suggestionText2.fontSize
		UnityEngine.UI.Text suggestionText3 = this.SuggestionText

		UnityEngine.Font font = suggestionText3.font

		System.Int32 fontSize2 = font.fontSize
		UnityEngine.UI.Text suggestionText4 = this.SuggestionText
		int325 = fontSize2

		UnityEngine.Font font2 = suggestionText4.font

		System.Int32 lineHeight = font2.lineHeight
		UnityEngine.UI.Image selectedSuggestionHighlight2 = this.SelectedSuggestionHighlight

		UnityEngine.RectTransform rectTransform2 = selectedSuggestionHighlight2.rectTransform
		UnityEngine.UI.Text suggestionText5 = this.SuggestionText
		ulong local91 = 0

		System.Single lineSpacing = suggestionText5.lineSpacing

		rectTransform2.anchoredPosition = local91
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	Engine.Console.GameEngineImplementation.IKeybinding Engine.Console.IConsoleUI.TryCreateKeybinding(System.String keybindingString, System.String scriptToRun)

		Engine.Console.GameEngineImplementation.IKeybinding iKeybinding = Engine.Console.Unity.ConsoleKeybinding_Unity.TryCreateKeybinding(keybindingString, scriptToRun) //(String keybindingString, String scriptToRun)
		return iKeybinding



	Generated Pseudocode:

	Declaring Type: Engine.Console.Unity.ConsoleUI_Unity
	System.Void .ctor()
		System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage> list = new System.Collections.Generic.List`1<Engine.Console.Unity.ConsoleUI_Unity/ConsoleMessage>()

		list..ctor()
		this._Messages = list

		base..ctor()
		return


