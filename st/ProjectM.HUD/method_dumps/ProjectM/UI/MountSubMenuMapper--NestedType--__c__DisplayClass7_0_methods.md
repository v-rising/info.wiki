Type: <>c__DisplayClass7_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass7_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass7_0
	System.Void <OnStartRunning>b__1()
		ulong local1 = 0
		ProjectM.UI.MountSubMenu menu = this.menu
		UnityEngine.RectTransform tagEditPopupNode = menu.TagEditPopupNode
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(tagEditPopupNode, local5) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.MountSubMenuMapper <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		    ProjectM.UI.MountSubMenuMapper <>4__this2 = this.<>4__this
		    Unity.Entities.Entity _Target = <>4__this2._Target

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.NameableInteractable>(entityManager, _Target, local1) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)
		        ProjectM.UI.MountSubMenuMapper <>4__this3 = this.<>4__this

		        System.String string = .ToString()
		        <>4__this3._PrevContainerTag = string
		        ProjectM.UI.MountSubMenu menu2 = this.menu
		        UnityEngine.RectTransform tagEditPopupNode2 = menu2.TagEditPopupNode

		        [instruction error - managed method being called is null]
		        ProjectM.UI.MountSubMenu menu3 = this.menu
		        ProjectM.UI.MountSubMenuMapper <>4__this4 = this.<>4__this
		        TMPro.TMP_InputField tagEditInputField = menu3.TagEditInputField
		        System.String _PrevContainerTag = <>4__this4._PrevContainerTag

		        [instruction error - managed method being called is null]
		        ProjectM.UI.MountSubMenuMapper <>4__this5 = this.<>4__this

		        if (string == 0)
		            System.String _PrevContainerTag2 = <>4__this5._PrevContainerTag

		            tagEditInputField.text = _PrevContainerTag2
		        else

		            <>4__this5.SetRandomHorseName()
		        endif
                

		        tagEditInputField.Select()
		        ProjectM.UI.MountSubMenu menu4 = this.menu
		        ProjectM.UI.SimpleStunButton saveTagButton = menu4.SaveTagButton
		        ulong local31 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(saveTagButton, local31) //(Object x, Object y)

		        if (boolean3 == False)
                    goto INSN_18102AC23
                endif
		        ProjectM.UI.MountSubMenu menu5 = this.menu
		        ProjectM.UI.SimpleStunButton saveTagButton2 = menu5.SaveTagButton
		        ulong local36 = 0

		        saveTagButton2.interactable = local36
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass7_0
	System.Void <OnStartRunning>b__2()
		ulong local1 = 0
		ProjectM.UI.MountSubMenu menu = this.menu
		TMPro.TMP_InputField tagEditInputField = menu.TagEditInputField
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(tagEditInputField, local6) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.MountSubMenu menu2 = this.menu
		    TMPro.TMP_InputField tagEditInputField2 = menu2.TagEditInputField
		    System.Int32 2 = 2

		    System.Boolean boolean2 = Project.Shared.ValidNameChecker.TryStripRegexPattern()
		    ulong local14 = 0

		    Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult()

		    if (validNameResult == 1)

		        ..ctor(local14) //(String source)
		        ProjectM.UI.MountSubMenuMapper <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		        ProjectM.UI.MountSubMenuMapper <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager
		        ProjectM.UI.MountSubMenuMapper <>4__this3 = this.<>4__this
		        Unity.Entities.Entity _Target = <>4__this3._Target

		        ProjectM.Network.NetworkId componentData = <>4__this2.GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.InteractEvents_Client/RenameInteractable>()
		        ProjectM.UI.MountSubMenuMapper <>4__this4 = this.<>4__this
		        ulong local28 = 0

		        Unity.Entities.EntityManager entityManager3 = <>4__this4.EntityManager
		        ProjectM.UI.MountSubMenuMapper <>4__this5 = this.<>4__this

		        ProjectM.NameableInteractable componentData2 = <>4__this4.GetComponentData<ProjectM.NameableInteractable>(local28) //(Entity entity)
		        ProjectM.UI.MountSubMenuMapper <>4__this6 = this.<>4__this
		          = componentData2.
		          = componentData2.
		          = componentData2.

		        Unity.Entities.EntityManager entityManager4 = <>4__this6.EntityManager
		        ProjectM.UI.MountSubMenuMapper <>4__this7 = this.<>4__this

		        <>4__this6.SetComponentData<ProjectM.NameableInteractable>()
		    endif
            
		    ProjectM.UI.MountSubMenu menu3 = this.menu
		    UnityEngine.RectTransform tagEditPopupNode = menu3.TagEditPopupNode
		    ulong local42 = 0

		    StunShared.UI.UIHelper.SetActive(tagEditPopupNode, local42) //(RectTransform transform, Boolean isActive)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass7_0
	System.Void <OnStartRunning>b__3()

		if (constant1 == 0)
		endif
        
		ProjectM.UI.MountSubMenu menu = this.menu
		UnityEngine.RectTransform tagEditPopupNode = menu.TagEditPopupNode
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(tagEditPopupNode, local4) //(Object x, Object y)

		if (boolean == False)
            goto INSN_18102B02D
        endif
		ProjectM.UI.MountSubMenu menu2 = this.menu
		UnityEngine.RectTransform tagEditPopupNode2 = menu2.TagEditPopupNode
		ulong local9 = 0

		StunShared.UI.UIHelper.SetActive(tagEditPopupNode2, local9) //(RectTransform transform, Boolean isActive)
		return

		INSN_18102B02D:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass7_0
	System.Void <OnStartRunning>b__4(System.String x)
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern()

		Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult()

		if (validNameResult == 1)
		    ProjectM.UI.MountSubMenuMapper <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.String string = <>4__this.Trim()
		    ulong local12 = 0

		    ..ctor(string) //(String source)
		    ProjectM.UI.MountSubMenuMapper <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager
		    ProjectM.UI.MountSubMenuMapper <>4__this3 = this.<>4__this
		    Unity.Entities.Entity _Target = <>4__this3._Target

		    ProjectM.Network.NetworkId componentData = <>4__this2.GetComponentData<ProjectM.Network.NetworkId>(_Target) //(Entity entity)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.InteractEvents_Client/RenameInteractable>()
		    ProjectM.UI.MountSubMenuMapper <>4__this4 = this.<>4__this
		    ulong local22 = 0

		    Unity.Entities.EntityManager entityManager3 = <>4__this4.EntityManager
		    ProjectM.UI.MountSubMenuMapper <>4__this5 = this.<>4__this

		    ProjectM.NameableInteractable componentData2 = <>4__this4.GetComponentData<ProjectM.NameableInteractable>(local22) //(Entity entity)
		    ulong local27 = 0
		      = componentData2.
		      = componentData2.
		      = componentData2.

		    Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		    ProjectM.UI.MountSubMenuMapper <>4__this6 = this.<>4__this
		      = fixedString64.
		    System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		    System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		    Unity.Entities.EntityManager entityManager4 = <>4__this6.EntityManager
		    ProjectM.UI.MountSubMenuMapper <>4__this7 = this.<>4__this
		    Unity.Entities.Entity _Target2 = <>4__this7._Target

		    <>4__this6.SetComponentData<ProjectM.NameableInteractable>(_Target2, local27) //(Entity entity, T componentData)
		endif
        
		ProjectM.UI.MountSubMenu menu = this.menu
		UnityEngine.RectTransform tagEditPopupNode = menu.TagEditPopupNode
		ulong local42 = 0

		StunShared.UI.UIHelper.SetActive(tagEditPopupNode, local42) //(RectTransform transform, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass7_0
	System.Void <OnStartRunning>b__5(System.String x)
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern()

		if (boolean != False)
		    ProjectM.UI.MountSubMenu menu = this.menu
		    TMPro.TMP_InputField tagEditInputField = menu.TagEditInputField

		    tagEditInputField.SetTextWithoutNotify()
		endif
        
		ProjectM.UI.MountSubMenu menu2 = this.menu
		ProjectM.UI.SimpleStunButton saveTagButton = menu2.SaveTagButton
		ulong local10 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(saveTagButton, local10) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18102B4CB
        endif
		ProjectM.UI.MountSubMenuMapper <>4__this = this.<>4__this
		System.String _PrevContainerTag = <>4__this._PrevContainerTag
		System.Int32 2 = 2

		System.Boolean boolean3 = .Equals(_PrevContainerTag, 2) //(String value, StringComparison comparisonType)

		if (boolean3 == False)
            goto INSN_18102B470
        endif

		INSN_18102B470:

		Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult()
		System.Boolean local21 = validNameResult == 1
		ProjectM.UI.MountSubMenu menu3 = this.menu
		ProjectM.UI.SimpleStunButton saveTagButton2 = menu3.SaveTagButton

		saveTagButton2.interactable = local21

		INSN_18102B4CB:
		return
		throw new System.NullReferenceException()


