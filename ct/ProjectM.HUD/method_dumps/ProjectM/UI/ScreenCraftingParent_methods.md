Type: ScreenCraftingParent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScreenCraftingParent
	System.Void SetActive(System.Boolean state)
		ProjectM.UI.CraftingProgress crafting = this.Crafting

		UnityEngine.GameObject gameObject = crafting.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, state) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScreenCraftingParent
	System.Void SetData(ProjectM.ManagedItemData outputData, ProjectM.RecipeData recipeData, ProjectM.QueuedWorkstationCraftAction craftAction)
		System.Int32 itemRequirementsCount = craftAction.ItemRequirementsCount
		ProjectM.UI.CraftingProgress crafting = this.Crafting
		UnityEngine.UI.Image[] icons = crafting.Icons
		UnityEngine.UI.Image local7 = icons[0]

		UnityEngine.GameObject gameObject = local7.gameObject
		ulong local11 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local11) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.CraftingProgress crafting2 = this.Crafting
		UnityEngine.UI.Image[] icons2 = crafting2.Icons
		UnityEngine.Sprite icon = outputData.Icon
		UnityEngine.UI.Image local16 = icons2[0]

		StunShared.UI.UIHelper.SetSprite(local16, icon) //(Image image, Sprite sprite)
		ProjectM.UI.CraftingProgress crafting3 = this.Crafting
		System.Int64 local18 = 1
		UnityEngine.UI.Image[] icons3 = crafting3.Icons

		if (local18 < icons3.Length)
		    UnityEngine.UI.Image[] icons4 = crafting3.Icons
		    UnityEngine.UI.Image image = icons4[local18]

		    UnityEngine.GameObject gameObject2 = image.gameObject
		    ulong local25 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject2, local25) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.CraftingProgress crafting4 = this.Crafting
		    local18 += 1
		endif
        
		ProjectM.UI.LocalizationTimeKeys keys = this.Keys
		ulong local28 = 0

		StunLocalization.LocalizedString localizedString = .BuildTimeString()
		ProjectM.UI.CraftingProgress crafting5 = this.Crafting
		LocalizedText timer = crafting5.Timer
		ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID

		timer.Set()
		ProjectM.UI.CraftingProgress crafting6 = this.Crafting
		LocalizedText action = crafting6.Action
		StunLocalization.LocalizationKey name = outputData.Name

		action.Set(name) //(LocalizationKey localizationKey)
		ProjectM.UI.CraftingProgress crafting7 = this.Crafting
		UnityEngine.UI.Image progress = crafting7.Progress

		progress.set_fillAmount()
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScreenCraftingParent
	System.Void .ctor()

		base..ctor()
		return


