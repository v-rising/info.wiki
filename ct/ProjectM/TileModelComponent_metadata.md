Type: ProjectM.Tiles.TileModelComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ContentTesting.IGameObjectContentTest
		ProjectM.ITileSnappable

	Field: OnlySpawnChildren
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RunCastleCleanupOnDeath
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: SnapType
		Type: ProjectM.TileSnapType
		Offset in Defining Type: 0x1A
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C2F900
		Ram Offset 0x182c30b00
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
		File Offset 0x02C2F9E0
		Ram Offset 0x182c30be0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: get_TestGroups:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x00CA7930
		Ram Offset 0x180ca8b30
		Virtual Method Slot: 7

	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C2FA70
		Ram Offset 0x182c30c70
		Virtual Method Slot: 8

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: TryGetTileSnappingSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01DFF900
		Ram Offset 0x181e00b00
		Virtual Method Slot: 9

		Parameter 0:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 1:
			Name: snapType
			Type: ProjectM.TileSnapType
			Default Value: 
		Parameter 2:
			Name: heightPlacementConfig
			Type: System.Nullable`1<ProjectM.HeightPlacementConfig>
			Default Value: 
	Method: TryGetStandardTileModelSnappingSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C2FB50
		Ram Offset 0x182c30d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: snapType
			Type: ProjectM.TileSnapType
			Default Value: 
		Parameter 3:
			Name: heightPlacementConfig
			Type: System.Nullable`1<ProjectM.HeightPlacementConfig>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E32720
		Ram Offset 0x181e33920
		Virtual Method Slot: 65535
