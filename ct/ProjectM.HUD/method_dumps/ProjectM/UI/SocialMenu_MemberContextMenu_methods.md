Type: SocialMenu_MemberContextMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberContextMenu
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData pointerEventData)
		this.Hovered = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberContextMenu
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData pointerEventData)
		this.Hovered = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberContextMenu
	System.Void Update()
		ulong local2 = 0

		System.Boolean mouseButtonDown = UnityEngine.Input.GetMouseButtonDown(local2) //(Int32 button)

		if (mouseButtonDown == False)
		    System.Int32 1 = 1

		    System.Boolean mouseButtonDown2 = UnityEngine.Input.GetMouseButtonDown(1) //(Int32 button)

		    if (mouseButtonDown2 == False)
                goto INSN_18238D189
            endif
		endif
        

		if (this.Hovered != False)
            goto INSN_18238D189
        endif

		UnityEngine.GameObject gameObject = base.gameObject
		ulong local9 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local9) //(GameObject gameObject, Boolean isActive)
		return

		INSN_18238D189:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberContextMenu
	System.Void SetActive(System.Boolean value)

		UnityEngine.GameObject gameObject = base.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, value) //(GameObject gameObject, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberContextMenu
	System.Void .ctor()

		base..ctor()
		return


