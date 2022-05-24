Type: ProjectM.UI.BuildMenuWallpaperOperation:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ParentWallpaperBlueprint
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CurrentPreviewedEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x4
		Has Default: False

	Field: OverriddenOrientation
		Type: ProjectM.WallpaperOrientation
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Issues
		Type: ProjectM.UI.BuildMenuWallpaperOperationIssues
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Active
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False
