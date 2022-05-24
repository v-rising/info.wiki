Type: LinkButton


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinkButton
	System.Void SetData(ProjectM.UI.LinkData linkData)
		this._LinkData = linkData
		UnityEngine.UI.Image icon = this.Icon
		UnityEngine.Sprite iconNormal = linkData.IconNormal

		icon.sprite = iconNormal
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinkButton
	System.Void Awake()
		ProjectM.UI.SimpleStunButton button = this.Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = button.m_OnClick

		m_OnClick.RemoveAllListeners()
		ProjectM.UI.SimpleStunButton button2 = this.Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = button2.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinkButton
	System.Void OnClick()
		ProjectM.UI.LinkData _LinkData = this._LinkData
		System.String string = _LinkData.URL

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(string) //(String value)

		if (isNullOrWhiteSpace == False)
		    ProjectM.UI.LinkData _LinkData2 = this._LinkData
		    System.String string2 = _LinkData2.URL

		    UnityEngine.Application.OpenURL(string2) //(String url)
		endif
        
		ulong local8 = 0

		UnityEngine.EventSystems.EventSystem current = UnityEngine.EventSystems.EventSystem.current
		ulong local11 = 0

		current.SetSelectedGameObject(local11) //(GameObject selected)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinkButton
	System.Void Update()
		ProjectM.UI.SimpleStunButton button = this.Button

		if (button.IsHovered != False)
		    ProjectM.UI.LinkData _LinkData = this._LinkData

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)
		        ProjectM.UI.LinkData _LinkData2 = this._LinkData
		        ProjectM.UI.SimpleStunButton button2 = this.Button
		        StunLocalization.LocalizationKey tooltip = _LinkData2.Tooltip

		        UnityEngine.Transform transform = button2.transform

		        UnityEngine.Vector3 position = .position
		        System.Int32 6 = 6

		        ProjectM.UI.TooltipManagerComponent.SetTooltip()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinkButton
	System.Void .ctor()

		base..ctor()
		return


