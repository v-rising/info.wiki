Type: LinksHUDElement


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDElement
	static System.Void RefreshData(ProjectM.UI.LinksHUDElement entry, ProjectM.UI.LinksHUDElement/Data data)
		UnityEngine.UI.Image icon = entry.Icon
		ulong local3 = 0

		if ( != local3)

		    UnityEngine.Color yellow = UnityEngine.Color.yellow
		else

		    UnityEngine.Color white = UnityEngine.Color.white
		endif
        

		icon.set_color()
		UnityEngine.Sprite icon2 = data.Icon
		UnityEngine.UI.Image icon3 = entry.Icon
		ProjectM.UI.HUDMenuType hUDMenuType = data.HUDMenuType

		icon3.sprite = icon2
		ProjectM.UI.HUDMenuType hUDMenuType2 = data.HUDMenuType
		LocalizedText keybind = entry.Keybind

		keybind.ForceSet()
		LocalizedText name = entry.Name

		name.Set()
		LocalizedText name2 = entry.Name

		UnityEngine.GameObject gameObject = name2.gameObject
		System.Boolean isHovered = entry.IsHovered

		StunShared.UI.UIHelper.SetActive(gameObject, isHovered) //(GameObject gameObject, Boolean isActive)
		LocalizedText highlight = entry.Highlight
		ulong local23 = 0

		UnityEngine.GameObject gameObject2 = highlight.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, local23) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LinksHUDElement
	System.Void .ctor()

		base..ctor()
		return


