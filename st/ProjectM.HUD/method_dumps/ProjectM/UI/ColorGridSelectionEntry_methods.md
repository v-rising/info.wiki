Type: ColorGridSelectionEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ColorGridSelectionEntry
	static System.Void RefreshData(ProjectM.UI.ColorGridSelectionEntry entry, ProjectM.UI.ColorGridSelectionEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> parent)
		UnityEngine.UI.Image local4 = entry.ColorSwatch

		local4.set_color()
		System.Int32 local6 = entry.EntryIndex
		UnityEngine.UI.Image local7 = entry.Selected



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ColorGridSelectionEntry
	static UnityEngine.Color CompColor(UnityEngine.Color color)
		. = 0
		. = 0
		. = 0
		. = 0

		UnityEngine.Color.RGBToHSV()

		UnityEngine.Color color = UnityEngine.Color.HSVToRGB()
		color.r = constant7
		return color



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ColorGridSelectionEntry
	System.Void .ctor()

		base..ctor()
		return


