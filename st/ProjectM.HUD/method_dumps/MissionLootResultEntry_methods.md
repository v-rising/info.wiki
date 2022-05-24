Type: MissionLootResultEntry


	Generated Pseudocode:

	Declaring Type: MissionLootResultEntry
	static System.Void RefreshData(MissionLootResultEntry entry, MissionLootResultEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<MissionLootResultEntry,MissionLootResultEntry/Data> parent)

		UnityEngine.GameObject gameObject = entry.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image icon = entry.Icon
		  = data.

		icon.set_sprite()
		LocalizedText name = entry.Name
		  = data.

		name.Set()
		LocalizedText amount = entry.Amount
		ulong local12 = 0

		UnityEngine.GameObject gameObject2 = amount.gameObject
		  = data.

		StunShared.UI.UIHelper.SetActive(gameObject2, local12) //(GameObject gameObject, Boolean isActive)
		LocalizedText amount2 = entry.Amount
		  = data.

		System.String string = .ToString()

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		amount2.SetKeyValue()
		LocalizedText amount3 = entry.Amount
		  = data.

		System.String string2 = .ToString()

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()

		amount3.SetKeyValue()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MissionLootResultEntry
	System.Void .ctor()

		base..ctor()
		return


