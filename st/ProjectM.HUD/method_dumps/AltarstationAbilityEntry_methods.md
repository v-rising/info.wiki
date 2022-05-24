Type: AltarstationAbilityEntry


	Generated Pseudocode:

	Declaring Type: AltarstationAbilityEntry
	static System.Void RefreshData(AltarstationAbilityEntry entry, AltarstationAbilityEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<AltarstationAbilityEntry,AltarstationAbilityEntry/Data> parent)
		UnityEngine.UI.Image icon = entry.Icon
		System.String keybind = data.Keybind

		icon.set_sprite()
		LocalizedText keybind2 = entry.Keybind
		System.String keybind3 = data.Keybind

		keybind2.ForceSet(keybind3) //(String text)
		LocalizedText name = entry.Name
		System.String keybind4 = data.Keybind

		name.Set()
		entry.EntryId = local17
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: AltarstationAbilityEntry
	System.Void .ctor()

		base..ctor()
		return


