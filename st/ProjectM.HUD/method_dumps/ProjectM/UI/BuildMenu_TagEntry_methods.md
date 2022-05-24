Type: BuildMenu_TagEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TagEntry
	static System.Void RefreshData(ProjectM.UI.BuildMenu_TagEntry entry, ProjectM.UI.BuildMenu_TagEntry/Data data, ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_TagEntry,ProjectM.UI.BuildMenu_TagEntry/Data> parent, System.Boolean showPanel)
		UnityEngine.Sprite icon = data.Icon
		LocalizedText name = entry.Name

		name.Set()
		UnityEngine.UI.Image icon2 = entry.Icon
		UnityEngine.Sprite icon3 = data.Icon

		icon2.sprite = icon3
		ProjectM.UI.SimpleStunButton button = entry.Button
		UnityEngine.Sprite icon4 = data.Icon

		button.set_ForceHilight()
		UnityEngine.UI.Image highlight = entry.Highlight
		ulong local19 = 0

		UnityEngine.GameObject gameObject = highlight.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, local19) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton button2 = entry.Button
		UnityEngine.UI.Navigation m_Navigation = button2.m_Navigation
		UnityEngine.UI.Selectable m_SelectOnDown = button2.m_Navigation.m_SelectOnDown

		button2.set_navigation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_TagEntry
	System.Void .ctor()

		base..ctor()
		return


