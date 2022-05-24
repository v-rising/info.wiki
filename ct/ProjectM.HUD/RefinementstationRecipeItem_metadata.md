Type: ProjectM.UI.RefinementstationRecipeItem:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.RefinementstationRecipeItem/Data

	Field: Selected
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Count
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _Guid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x88
		Has Default: False

	Method: get_Guid:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00C829C0
		Ram Offset 0x180c83bc0
		Virtual Method Slot: 65535

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02738940
		Ram Offset 0x182739b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.RefinementstationRecipeItem
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.RefinementstationRecipeItem/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RefinementstationRecipeItem, ProjectM.UI.RefinementstationRecipeItem/Data>
			Default Value: 
	Method: IsHilighted:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x027388C0
		Ram Offset 0x182739ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RefinementstationRecipeItem, ProjectM.UI.RefinementstationRecipeItem/Data>
			Default Value: 
		Parameter 2:
			Name: entry
			Type: ProjectM.UI.RefinementstationRecipeItem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535
