Type: GenericPopup


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GenericPopup
	System.Void OnAwake()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GenericPopup
	System.Void OnShow()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GenericPopup
	System.Void Awake()
		ProjectM.UI.SimpleStunButton confirmButton = this.ConfirmButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = confirmButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'HandleConfirmClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton cancelButton = this.CancelButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = cancelButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'<Awake>b__5_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)

		MagicaCloth.Define/Error error = base.VerifyData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GenericPopup
	System.Void HandleConfirmClicked()
		System.Action confirmAction = this.ConfirmAction

		if (confirmAction != 0)

		    confirmAction.Invoke()
		endif
        

		UnityEngine.GameObject gameObject = base.gameObject
		ulong local6 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local6) //(GameObject gameObject, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GenericPopup
	System.Void Show(System.Action confirmAction)
		this.ConfirmAction = confirmAction

		UnityEngine.GameObject gameObject = base.gameObject
		System.Int64 local5 = 1

		StunShared.UI.UIHelper.SetActive(gameObject, local5) //(GameObject gameObject, Boolean isActive)

		MagicaCloth.Define/Error error = base.VerifyData()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GenericPopup
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GenericPopup
	System.Void <Awake>b__5_0()

		UnityEngine.GameObject gameObject = base.gameObject
		ulong local4 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local4) //(GameObject gameObject, Boolean isActive)
		return


