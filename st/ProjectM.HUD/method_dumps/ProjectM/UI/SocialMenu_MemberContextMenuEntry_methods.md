Type: SocialMenu_MemberContextMenuEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberContextMenuEntry
	System.Action get_OnClick()
		System.Action OnClick = this.<OnClick>k__BackingField
		return OnClick



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberContextMenuEntry
	System.Void set_OnClick(System.Action value)
		this.<OnClick>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberContextMenuEntry
	System.Boolean get_Interactable()
		ProjectM.UI.SimpleStunButton _Button = this._Button
		System.Boolean m_Interactable = _Button.m_Interactable
		return m_Interactable
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberContextMenuEntry
	System.Void set_Interactable(System.Boolean value)
		ProjectM.UI.SimpleStunButton _Button = this._Button

		_Button.interactable = value
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberContextMenuEntry
	System.Void Awake()

		ProjectM.UI.SimpleStunButton component = base.GetComponent<ProjectM.UI.SimpleStunButton>()
		this._Button = component



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberContextMenuEntry
	System.Void Initialize(StunLocalization.LocalizationKey text, UnityEngine.Transform parent, System.Boolean interactable, System.Action onClick)
		LocalizedText text = this.Text

		text.Set()

		UnityEngine.Transform transform = base.transform
		ulong local11 = 0

		transform.SetParent(parent, local11) //(Transform parent, Boolean worldPositionStays)
		this.<OnClick>k__BackingField = 0
		ProjectM.UI.SimpleStunButton _Button = this._Button

		_Button.interactable = interactable
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberContextMenuEntry
	System.Void .ctor()

		base..ctor()
		return


