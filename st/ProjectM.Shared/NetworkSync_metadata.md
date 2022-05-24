Type: ProjectM.Network.NetworkSync:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Network.NetworkSync/RelativeOptimizedPos

	Static Field: PREFAB_GUID_BYTE_SIZE
		Type: System.Int32
		Offset in Defining Type: 0x2FF2B
		Has Default: True
		Default Value: 4

	Static Field: MaxRelativeOptimizedPos
		Type: System.Int32
		Offset in Defining Type: 0x2FF2B
		Has Default: True
		Default Value: 10

	Static Field: MaxTransformIndexCountPerChunk
		Type: System.Int32
		Offset in Defining Type: 0x3000C
		Has Default: True
		Default Value: 4095

	Static Field: NETWORK_ID_AND_PREFABGUID_SIZE_IN_BITS
		Type: System.Int32
		Offset in Defining Type: 0x7517994
		Has Default: False

	Method: WriteNetworkId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D31ED0
		Ram Offset 0x181d32ad0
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
		File Offset 0x01D30D80
		Ram Offset 0x181d31980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteRangedFloat:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D32140
		Ram Offset 0x181d32d40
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
		File Offset 0x01D30F30
		Ram Offset 0x181d31b30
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
		File Offset 0x01D31A60
		Ram Offset 0x181d32660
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
		File Offset 0x01D30B90
		Ram Offset 0x181d31790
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
		File Offset 0x01D31F20
		Ram Offset 0x181d32b20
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
		File Offset 0x01D30DC0
		Ram Offset 0x181d319c0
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
		File Offset 0x01D32860
		Ram Offset 0x181d33460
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
		File Offset 0x01D32810
		Ram Offset 0x181d33410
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
		File Offset 0x01D31650
		Ram Offset 0x181d32250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteChunkSceneId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D318D0
		Ram Offset 0x181d324d0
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
		File Offset 0x01D31800
		Ram Offset 0x181d32400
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
		File Offset 0x01D30AC0
		Ram Offset 0x181d316c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteRelativeTerrainChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D32490
		Ram Offset 0x181d33090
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
		File Offset 0x01D32240
		Ram Offset 0x181d32e40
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
		File Offset 0x01D31490
		Ram Offset 0x181d32090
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
		File Offset 0x01D30FF0
		Ram Offset 0x181d31bf0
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
		File Offset 0x01D310D0
		Ram Offset 0x181d31cd0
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
		File Offset 0x01D322F0
		Ram Offset 0x181d32ef0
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
		File Offset 0x01D31350
		Ram Offset 0x181d31f50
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
		File Offset 0x01D32610
		Ram Offset 0x181d33210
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
		File Offset 0x01D31520
		Ram Offset 0x181d32120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteBitsUpTo64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D31710
		Ram Offset 0x181d32310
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
		File Offset 0x01D31760
		Ram Offset 0x181d32360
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
		File Offset 0x01D309D0
		Ram Offset 0x181d315d0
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
		File Offset 0x01D30A20
		Ram Offset 0x181d31620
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
		File Offset 0x01D316A0
		Ram Offset 0x181d322a0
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
		File Offset 0x01D30970
		Ram Offset 0x181d31570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteLocalizationKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D31E00
		Ram Offset 0x181d32a00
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
		File Offset 0x01D30CC0
		Ram Offset 0x181d318c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteColor32:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D31A00
		Ram Offset 0x181d32600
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
		File Offset 0x008BF6D0
		Ram Offset 0x1808c02d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: WriteHalf:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D31DF0
		Ram Offset 0x181d329f0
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
		File Offset 0x01D30CB0
		Ram Offset 0x181d318b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01D32910
		Ram Offset 0x181d33510
		Virtual Method Slot: 65535
