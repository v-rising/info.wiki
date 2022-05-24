Type: ProjectM.Network.NetworkSync:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Network.NetworkSync/RelativeOptimizedPos

	Static Field: PREFAB_GUID_BYTE_SIZE
		Type: System.Int32
		Offset in Defining Type: 0x87D50
		Has Default: True
		Default Value: 4

	Static Field: NETWORK_ID_AND_PREFABGUID_SIZE_IN_BITS
		Type: System.Int32
		Offset in Defining Type: 0x87DCD
		Has Default: False

	Static Field: MaxTransformIndexCountPerChunk
		Type: System.Int32
		Offset in Defining Type: 0x87DD0
		Has Default: True
		Default Value: 4095

	Static Field: MaxRelativeOptimizedPos
		Type: System.Int32
		Offset in Defining Type: 0x7459EE0
		Has Default: True
		Default Value: 10

	Method: WriteNetworkId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386CF90
		Ram Offset 0x18386e190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: ReadNetworkId:
		Accessibility: Public
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x0386BE40
		Ram Offset 0x18386d040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteRangedFloat:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386D200
		Ram Offset 0x18386e400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: min
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: max
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: decimals
			Type: System.Int32
			Default Value: 
	Method: ReadRangedFloat:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0386BFF0
		Ram Offset 0x18386d1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: min
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: max
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: decimals
			Type: System.Int32
			Default Value: 
	Method: WriteDirection2D:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386CB20
		Ram Offset 0x18386dd20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: direction
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: numOfBits
			Type: System.Int32
			Default Value: 12
		Parameter 3:
			Name: canBeZero
			Type: System.Boolean
			Default Value: False
	Method: ReadDirection2D:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x0386BC50
		Ram Offset 0x18386ce50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: numOfBits
			Type: System.Int32
			Default Value: 12
		Parameter 2:
			Name: canBeZero
			Type: System.Boolean
			Default Value: False
	Method: WriteQuaternion2D:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386CFE0
		Ram Offset 0x18386e1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 2:
			Name: numOfBits
			Type: System.Int32
			Default Value: 12
	Method: ReadQuaternion2D:
		Accessibility: Public
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x0386BE80
		Ram Offset 0x18386d080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: numOfBits
			Type: System.Int32
			Default Value: 12
	Method: WriteTerrainChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386D920
		Ram Offset 0x18386eb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: chunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: WriteTerrainChunkUnclamped:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386D8D0
		Ram Offset 0x18386ead0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: chunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: ReadTerrainChunk:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunk
		File Offset 0x0386C710
		Ram Offset 0x18386d910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteChunkSceneId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386C990
		Ram Offset 0x18386db90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: chunkSceneId
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
	Method: WriteChunkSceneIdUnclamped:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386C8C0
		Ram Offset 0x18386dac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: chunkSceneId
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
	Method: ReadChunkSceneId:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkSceneId
		File Offset 0x0386BB80
		Ram Offset 0x18386cd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteRelativeTerrainChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386D550
		Ram Offset 0x18386e750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: chunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 2:
			Name: relativeToChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: WriteRelativeChunkSceneId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386D300
		Ram Offset 0x18386e500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: chunk
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
		Parameter 2:
			Name: relativeToChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: ReadRelativeTerrainChunk:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunk
		File Offset 0x0386C550
		Ram Offset 0x18386d750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: relativeToChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: ReadRelativeChunkSceneId:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkSceneId
		File Offset 0x0386C0B0
		Ram Offset 0x18386d2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: relativeToChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: ReadRelativePos:
		Accessibility: Private
		Return Type: ProjectM.Terrain.TerrainChunk
		File Offset 0x0386C190
		Ram Offset 0x18386d390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: relativeToChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 2:
			Name: relativeOptimizedPos
			Type: ProjectM.Network.NetworkSync/RelativeOptimizedPos
			Default Value: 
	Method: WriteRelativeStaticTransformIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386D3B0
		Ram Offset 0x18386e5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: staticTransformIndex
			Type: ProjectM.StaticTransformIndex
			Default Value: 
		Parameter 2:
			Name: relativeToChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: ReadRelativeStaticTransformIndex:
		Accessibility: Public
		Return Type: ProjectM.StaticTransformIndex
		File Offset 0x0386C410
		Ram Offset 0x18386d610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: relativeToChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: WriteStaticTransformIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386D6D0
		Ram Offset 0x18386e8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: staticTransformIndex
			Type: ProjectM.StaticTransformIndex
			Default Value: 
	Method: ReadStaticTransformIndex:
		Accessibility: Public
		Return Type: ProjectM.StaticTransformIndex
		File Offset 0x0386C5E0
		Ram Offset 0x18386d7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteBitsUpTo64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386C7D0
		Ram Offset 0x18386d9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: bitArray
			Type: Unity.Collections.NativeBitArray
			Default Value: 
		Parameter 2:
			Name: srcStartIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: bitCount
			Type: System.Int32
			Default Value: 
	Method: WriteBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386C820
		Ram Offset 0x18386da20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: bitArray
			Type: Unity.Collections.NativeBitArray
			Default Value: 
		Parameter 2:
			Name: srcStartIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: bitCount
			Type: System.Int32
			Default Value: 
	Method: ReadBitsUpTo64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386BA90
		Ram Offset 0x18386cc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: bitArray
			Type: Unity.Collections.NativeBitArray
			Default Value: 
		Parameter 2:
			Name: destStartIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: bitCount
			Type: System.Int32
			Default Value: 
	Method: ReadBits:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386BAE0
		Ram Offset 0x18386cce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: bitArray
			Type: Unity.Collections.NativeBitArray
			Default Value: 
		Parameter 2:
			Name: destStartIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: bitCount
			Type: System.Int32
			Default Value: 
	Method: WriteAssetGuid:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386C760
		Ram Offset 0x18386d960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: assetGuid
			Type: ProjectM.AssetGuid
			Default Value: 
	Method: ReadAssetGuid:
		Accessibility: Public
		Return Type: ProjectM.AssetGuid
		File Offset 0x0386BA30
		Ram Offset 0x18386cc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteLocalizationKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386CEC0
		Ram Offset 0x18386e0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: localizationKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: ReadLocalizationKey:
		Accessibility: Public
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x0386BD80
		Ram Offset 0x18386cf80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteColor32:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386CAC0
		Ram Offset 0x18386dcc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: color
			Type: UnityEngine.Color32
			Default Value: 
	Method: ReadColor32:
		Accessibility: Public
		Return Type: UnityEngine.Color32
		File Offset 0x01F3DE70
		Ram Offset 0x181f3f070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteHalf:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386CEB0
		Ram Offset 0x18386e0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: half
			Type: Unity.Mathematics.half
			Default Value: 
	Method: ReadHalf:
		Accessibility: Public
		Return Type: Unity.Mathematics.half
		File Offset 0x0386BD70
		Ram Offset 0x18386cf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386D9D0
		Ram Offset 0x18386ebd0
		Virtual Method Slot: 65535
