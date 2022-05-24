Type: ProjectM.Terrain.BakedTerrain:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.IDeepDuplicateCallbackReceiver

	Field: BakedDataSelectable
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TriggerSurfaceRefresh
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: _SurfaceTextureManager
		Type: ProjectM.Terrain.SurfaceTextureManager
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ChunkCoordinate
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CurrentTerrainVersion
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RawTerrain
		Type: ProjectM.Terrain.TerrainTileMapData
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_TriggerSurfaceRefresh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D3B4E0
		Ram Offset 0x180d3c6e0
		Virtual Method Slot: 65535

	Method: set_TriggerSurfaceRefresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D3B500
		Ram Offset 0x180d3c700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x032D0C40
		Ram Offset 0x1832d1e40
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x032D0BB0
		Ram Offset 0x1832d1db0
		Virtual Method Slot: 65535

	Method: ReapplyBakedDataSelectable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x032D0CC0
		Ram Offset 0x1832d1ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bakedTerrain
			Type: ProjectM.Terrain.BakedTerrain
			Default Value: 
	Method: FillTexture:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x032D0A60
		Ram Offset 0x1832d1c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: values
			Type: System.Int32[]
			Default Value: 
		Parameter 1:
			Name: colors
			Type: Unity.Collections.NativeArray`1<UnityEngine.Color32>
			Default Value: 
		Parameter 2:
			Name: xSize
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: ySize
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: rotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x032D0850
		Ram Offset 0x1832d1a50
		Virtual Method Slot: 4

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
	Method: GetChunkConversionLowerBoundWorldOffset:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x02A27D10
		Ram Offset 0x182a28f10
		Virtual Method Slot: 65535

	Method: TriggerDirtyChange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefab
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
	Method: OnAfterDuplicate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5

	Method: OnAfterSceneDuplicate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x032D10C0
		Ram Offset 0x1832d22c0
		Virtual Method Slot: 65535

	Method: <ReapplyBakedDataSelectable>g__RecursiveApplyHideFlags|11_0:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x032D0EC0
		Ram Offset 0x1832d20c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: flags
			Type: UnityEngine.HideFlags
			Default Value: 