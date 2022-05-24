Type: ProjectM.WallpaperAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.WallpaperAuthoring/WallpaperStyle

	Field: Styles
		Type: ProjectM.WallpaperAuthoring/WallpaperStyle[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MeshVariationPrefabs
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ObjectSplits
		Type: ProjectM.ObjectSplits
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6DAE0
		Ram Offset 0x184a6e6e0
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6E150
		Ram Offset 0x184a6ed50
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
