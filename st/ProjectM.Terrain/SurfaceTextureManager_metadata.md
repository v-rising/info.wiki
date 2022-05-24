Type: ProjectM.Terrain.SurfaceTextureManager:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Terrain.SurfaceTextureManager/ChunkAllocator
		ProjectM.Terrain.SurfaceTextureManager/TextureIndexData
		ProjectM.Terrain.SurfaceTextureManager/NewTextureIndexData
		ProjectM.Terrain.SurfaceTextureManager/SurfaceTextureMode
		ProjectM.Terrain.SurfaceTextureManager/MergeCoreAndAdditiveTexturesJob
		ProjectM.Terrain.SurfaceTextureManager/UpdateHeightTextureJob
		ProjectM.Terrain.SurfaceTextureManager/UpdateChunkBindingsJob
		ProjectM.Terrain.SurfaceTextureManager/<>c

	Static Field: _Singleton
		Type: ProjectM.Terrain.SurfaceTextureManager
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: MaxActiveTextureCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Field: _IndexCornerTexture
		Type: UnityEngine.RenderTexture
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _WeightCornerTexture
		Type: UnityEngine.RenderTexture
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _HeightMaps
		Type: UnityEngine.Texture2DArray
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ChunkMappingTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Exists
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _SurfacePalette
		Type: SurfacePalette
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _Allocator
		Type: ProjectM.Terrain.SurfaceTextureManager/ChunkAllocator
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _IndexMapUploadTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _WeightMapUploadTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _TerrainTextureUploadShader
		Type: UnityEngine.ComputeShader
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _IndexMapData
		Type: Unity.Collections.NativeArray`1<UnityEngine.Color32>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _WeightMapData
		Type: Unity.Collections.NativeArray`1<UnityEngine.Color32>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _HeightMapData
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0xC8
		Has Default: False

	Method: TryFindSingleton:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011177C0
		Ram Offset 0x1811183c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: surfaceTextureManager
			Type: ProjectM.Terrain.SurfaceTextureManager
			Default Value: 
	Method: get_IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01119310
		Ram Offset 0x181119f10
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01116DE0
		Ram Offset 0x1811179e0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01119300
		Ram Offset 0x181119f00
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01116CB0
		Ram Offset 0x1811178b0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01116C90
		Ram Offset 0x181117890
		Virtual Method Slot: 65535

	Method: DeallocateAllActiveChunks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01116A20
		Ram Offset 0x181117620
		Virtual Method Slot: 65535

	Method: UpdateGlobalShaderVariables:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01119030
		Ram Offset 0x181119c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: surfacePalette
			Type: SurfacePalette
			Default Value: 
	Method: SetGlobalTerrainShaderProperties:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011175E0
		Ram Offset 0x1811181e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseMaps
			Type: UnityEngine.Texture2DArray
			Default Value: 
		Parameter 1:
			Name: maskMaps
			Type: UnityEngine.Texture2DArray
			Default Value: 
		Parameter 2:
			Name: normalMaps
			Type: UnityEngine.Texture2DArray
			Default Value: 
		Parameter 3:
			Name: indexTextures
			Type: UnityEngine.Texture
			Default Value: 
		Parameter 4:
			Name: weightTextures
			Type: UnityEngine.Texture
			Default Value: 
		Parameter 5:
			Name: heightTextures
			Type: UnityEngine.Texture2DArray
			Default Value: 
		Parameter 6:
			Name: chunkMappingTexture
			Type: UnityEngine.Texture2D
			Default Value: 
		Parameter 7:
			Name: chunkMapTextureScale
			Type: UnityEngine.Vector4
			Default Value: 
		Parameter 8:
			Name: worldSpaceOffset
			Type: UnityEngine.Vector4
			Default Value: 
		Parameter 9:
			Name: worldScale
			Type: UnityEngine.Vector4
			Default Value: 
		Parameter 10:
			Name: uvScale
			Type: System.Single
			Default Value: 
	Method: UpdateGlobalIndexMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01118E60
		Ram Offset 0x181119a60
		Virtual Method Slot: 65535

	Method: Deallocate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01116A30
		Ram Offset 0x181117630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: applyGlobalIndexMap
			Type: System.Boolean
			Default Value: 
	Method: TryManualAllocation:
		Accessibility: Public
		Return Type: ProjectM.Terrain.SurfaceAllocationState
		File Offset 0x01117CF0
		Ram Offset 0x1811188f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: currentFrame
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: applyGlobalIndexMap
			Type: System.Boolean
			Default Value: 
	Method: UpdateChunkControlAndIndexMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01118260
		Ram Offset 0x181118e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: indexValues
			Type: Unity.Collections.NativeArray`1<UnityEngine.Color32>
			Default Value: 
		Parameter 2:
			Name: weightValues
			Type: Unity.Collections.NativeArray`1<UnityEngine.Color32>
			Default Value: 
		Parameter 3:
			Name: mode
			Type: ProjectM.Terrain.SurfaceTextureManager/SurfaceTextureMode
			Default Value: 
		Parameter 4:
			Name: additiveIndexValues
			Type: Unity.Collections.NativeArray`1<UnityEngine.Color32>
			Default Value: 
		Parameter 5:
			Name: additiveControlValues
			Type: Unity.Collections.NativeArray`1<UnityEngine.Color32>
			Default Value: 
		Parameter 6:
			Name: additiveEnabledStates
			Type: Unity.Collections.NativeArray`1<System.Boolean>
			Default Value: 
	Method: UpdateChunkHeightMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01118D40
		Ram Offset 0x181119940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: compressedHeightValues
			Type: Unity.Collections.NativeArray`1<System.UInt16>
			Default Value: 
	Method: UpdateChunkBindings:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk, ProjectM.Terrain.SurfaceAllocationState>
		File Offset 0x011180E0
		Ram Offset 0x181118ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunksInCamera
			Type: Unity.Collections.NativeList`1<ProjectM.Terrain.TerrainChunk>
			Default Value: 
		Parameter 1:
			Name: currentFrame
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: resultAllocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: DumpTextures:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01116A90
		Ram Offset 0x181117690
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535

	Method: <DumpTextures>g__EncodeTextureArrayToPng|38_0:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01117E70
		Ram Offset 0x181118a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefix
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: texture2DArray
			Type: UnityEngine.Texture2DArray
			Default Value: 