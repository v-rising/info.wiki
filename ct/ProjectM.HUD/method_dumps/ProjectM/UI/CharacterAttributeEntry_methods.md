Type: CharacterAttributeEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterAttributeEntry
	static System.Void RefreshData(ProjectM.UI.CharacterAttributeEntry entry, ProjectM.UI.CharacterAttributeEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.CharacterAttributeEntry,ProjectM.UI.CharacterAttributeEntry/Data> parent)
		  = data.
		ProjectM.UI.CharacterAttributeEntry entry_Headline = entry.Entry_Headline

		if (constant6 != 0)

		    if (constant6 != 0)

		        if (constant6 == 1)

		            UnityEngine.GameObject gameObject = entry_Headline.gameObject
		            ulong local9 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject, local9) //(GameObject gameObject, Boolean isActive)
		            ProjectM.UI.CharacterAttributeEntry entry_Header = entry.Entry_Header

		            UnityEngine.GameObject gameObject2 = entry_Header.gameObject
		            ulong local14 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject2, local14) //(GameObject gameObject, Boolean isActive)
		            ProjectM.UI.CharacterAttributeEntry entry_SubHeader = entry.Entry_SubHeader

		            UnityEngine.GameObject gameObject3 = entry_SubHeader.gameObject
		            System.Int64 local19 = 1

		            StunShared.UI.UIHelper.SetActive(gameObject3, local19) //(GameObject gameObject, Boolean isActive)
		        else

		            UnityEngine.GameObject gameObject4 = entry_Headline.gameObject
		            ulong local24 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject4, local24) //(GameObject gameObject, Boolean isActive)
		            ProjectM.UI.CharacterAttributeEntry entry_Header2 = entry.Entry_Header

		            UnityEngine.GameObject gameObject5 = entry_Header2.gameObject
		            System.Int64 local29 = 1

		            StunShared.UI.UIHelper.SetActive(gameObject5, local29) //(GameObject gameObject, Boolean isActive)
		            ProjectM.UI.CharacterAttributeEntry entry_SubHeader2 = entry.Entry_SubHeader

		            UnityEngine.GameObject gameObject6 = entry_SubHeader2.gameObject
		            ulong local34 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject6, local34) //(GameObject gameObject, Boolean isActive)
		        else

		            UnityEngine.GameObject gameObject7 = entry_Headline.gameObject
		            System.Int64 local39 = 1

		            StunShared.UI.UIHelper.SetActive(gameObject7, local39) //(GameObject gameObject, Boolean isActive)
		            ProjectM.UI.CharacterAttributeEntry entry_Header3 = entry.Entry_Header

		            UnityEngine.GameObject gameObject8 = entry_Header3.gameObject
		            ulong local44 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject8, local44) //(GameObject gameObject, Boolean isActive)
		            ProjectM.UI.CharacterAttributeEntry entry_SubHeader3 = entry.Entry_SubHeader

		            UnityEngine.GameObject gameObject9 = entry_SubHeader3.gameObject
		            ulong local49 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject9, local49) //(GameObject gameObject, Boolean isActive)
		            ProjectM.UI.CharacterAttributeEntry entry_Headline2 = entry.Entry_Headline
		        endif
                
		        ProjectM.UI.CharacterAttributeEntry entry_Core = entry.Entry_Core

		        ProjectM.UI.CharacterAttributeEntry.CopyUI(entry_Core, entry_Headline2) //(CharacterAttributeEntry core, CharacterAttributeEntry entry)
		          = data.
		        entry_Headline2.Desc = entry_Headline2
		        LocalizedText text = entry_Headline2.Text
		          = data.

		        text.Set()
		        LocalizedText value = entry_Headline2.Value

		        UnityEngine.GameObject gameObject10 = value.gameObject
		          = data.
		        System.Boolean local60 = data.Value != 2

		        StunShared.UI.UIHelper.SetActive(gameObject10, local60) //(GameObject gameObject, Boolean isActive)
		        ProjectM.UI.CharacterAttributeEntry/AttributeValue value2 = data.Value
		          = data.

		        if (value2 == 2)
                    goto INSN_182703EA5
                endif

		        if (value2 != 0)
                    goto INSN_182703EC2
                endif
		        LocalizedText value3 = entry_Headline2.Value
		          = data.

		        StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		        value3.SetKeyValue()

		        INSN_182703EA5:
		        return

		        INSN_182703EC2:

		        if (localizedKeyValue == 1)

		            StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		        endwhile
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterAttributeEntry
	static System.Void CopyUI(ProjectM.UI.CharacterAttributeEntry core, ProjectM.UI.CharacterAttributeEntry entry)

		UnityEngine.GameObject gameObject = core.gameObject

		UnityEngine.UI.LayoutElement component = gameObject.GetComponent<UnityEngine.UI.LayoutElement>()

		UnityEngine.GameObject gameObject2 = entry.gameObject

		UnityEngine.UI.LayoutElement component2 = gameObject2.GetComponent<UnityEngine.UI.LayoutElement>()

		UnityEngine.GameObject gameObject3 = core.gameObject

		UnityEngine.RectTransform component3 = gameObject3.GetComponent<UnityEngine.RectTransform>()
		LocalizedText text = entry.Text
		core.Text = text
		LocalizedText value = entry.Value
		core.Value = value
		System.String desc = entry.Desc
		core.Desc = desc

		System.Single preferredHeight = component2.preferredHeight

		component.preferredHeight = preferredHeight

		System.Single preferredWidth = component2.preferredWidth
		preferredHeight = preferredWidth

		component.preferredWidth = preferredHeight

		System.Single preferredWidth2 = component2.preferredWidth

		System.Single preferredHeight2 = component2.preferredHeight

		component3.set_sizeDelta()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterAttributeEntry
	System.Void .ctor()

		base..ctor()
		return


