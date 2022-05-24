Type: DebugMenuTabButton


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuTabButton
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuTabButton
	System.Void OnDisable()
		UnityEngine.UI.Button theButton = this.TheButton
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick = theButton.m_OnClick

		m_OnClick.RemoveAllListeners()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuTabButton
	System.Void Initialize(System.String buttonText, UnityEngine.Events.UnityAction onButtonClick)
		TMPro.TMP_Text buttonText = this.ButtonText

		buttonText.text = buttonText
		UnityEngine.UI.Button theButton = this.TheButton
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick = theButton.m_OnClick

		m_OnClick.AddListener(onButtonClick) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuTabButton
	System.Void .ctor()

		base..ctor()
		return


