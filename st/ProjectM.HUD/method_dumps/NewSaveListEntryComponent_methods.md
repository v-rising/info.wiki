Type: NewSaveListEntryComponent


	Generated Pseudocode:

	Declaring Type: NewSaveListEntryComponent
	System.Void Initialize(System.Action onClick, System.Action onDoubleClick)
		NewSaveListEntryComponent/<>c__DisplayClass5_0 enumeratorInstance = new NewSaveListEntryComponent/<>c__DisplayClass5_0()

		enumeratorInstance..ctor()
		enumeratorInstance.onClick = onClick
		enumeratorInstance.onDoubleClick = onDoubleClick
		ProjectM.UI.SimpleStunButton button = this.Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = button.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(enumeratorInstance, {'<Initialize>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton button2 = this.Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnDoubleClick = button2.m_OnDoubleClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(enumeratorInstance, {'<Initialize>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnDoubleClick.AddListener(unityAction2) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: NewSaveListEntryComponent
	System.Void RefreshData(SaveListEntryData uiData, System.Boolean isSelected)
		System.DateTime lastSaved = uiData.LastSaved
		this.Data = constant6
		this.Data = lastSaved
		ProjectM.UI.SimpleStunButton button = this.Button
		System.DateTime lastSaved2 = uiData.LastSaved

		button.ForceHilight = isSelected
		LocalizedText nameText = this.NameText
		ulong local10 = 0

		nameText.ForceSet()
		LocalizedText gameModeText = this.GameModeText
		  = local10.

		gameModeText.ForceSet("") //(String text)
		LocalizedText lastSaved3 = this.LastSaved

		System.String string = .ToString("g") //(String format)

		lastSaved3.ForceSet(string) //(String text)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: NewSaveListEntryComponent
	System.Void .ctor()

		base..ctor()
		return


