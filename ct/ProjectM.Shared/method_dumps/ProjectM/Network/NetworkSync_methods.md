Type: NetworkSync


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteNetworkId(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.Network.NetworkId networkId)
		System.Int32 local3 = networkId.Index
		ulong local4 = 0

		System.Int32 int32 = netBuffer.WriteRangedInteger(local4, 0xFFFFE, local3) //(Int32 min, Int32 max, Int32 value)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static ProjectM.Network.NetworkId ReadNetworkId(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local3 = 0

		System.Int32 int32 = netBuffer.ReadRangedInteger(local3, 0xFFFFE) //(Int32 min, Int32 max)

		System.Byte byte = netBuffer.ReadByte()
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteRangedFloat(Stunlock.Network.NetBufferOut& netBuffer, System.Single value, System.Single min, System.Single max, System.Int32 decimals)
		ulong local5 = 0
		ulong local7 = 0

		if (netBuffer == )

		    if (value > min)
		    endif
            

		    if (netBuffer != local5)
                goto INSN_18386E4B5
            endif

		    if (max <= value)
                goto INSN_18386E4B5
            endif
		    System.Int32 -1 = 4294967295

		    INSN_18386E4B5:

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local7, local5, -1) //(Int32 min, Int32 max, Int32 value)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Single ReadRangedFloat(Stunlock.Network.NetBufferIn& netBuffer, System.Single min, System.Single max, System.Int32 decimals)
		return min
		ulong local4 = 0
		ulong local6 = 0

		System.Int32 int32 = netBuffer.ReadRangedInteger(local6, local4) //(Int32 min, Int32 max)
		return constant3



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteDirection2D(Stunlock.Network.NetBufferOut& netBuffer, Unity.Mathematics.float2& direction, System.Int32 numOfBits, System.Boolean canBeZero)

		if (canBeZero != False)

		    if (canBeZero == False)

		        if (canBeZero == False)
		        else
		            ulong local5 = 0
		        endif
                

		        netBuffer.Write(local5) //(Boolean value)

		        if (local5 != 0)
                    goto INSN_18386E091
                endif
		    endif
            
		    System.Single local13 = local12 / 3.1415927

		    if (local13 <= 1)
                goto INSN_18386DFCF
            endif

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18386DFB5
            endif

		    if (local13 <= 1)
                goto INSN_18386DFB9
            endif

		    INSN_18386DFB5:

		    INSN_18386DFB9:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18386DFCC
            endif

		    INSN_18386DFCC:

		    INSN_18386DFCF:

		    if (local19 <= 0x7F800000)
                goto INSN_18386E024
            endif

		    UnityEngine.Debug.LogError("angle is nan.") //(Object message)
		    ulong local21 = 0

		    INSN_18386E024:

		    UnityEngine.Debug.LogError("angle is inf.") //(Object message)
		    ulong local23 = 0

		    netBuffer.WriteSignedSingle(local23, numOfBits) //(Single value, Int32 numberOfBits)

		    INSN_18386E091:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static Unity.Mathematics.float2 ReadDirection2D(Stunlock.Network.NetBufferIn& netBuffer, System.Int32 numOfBits, System.Boolean canBeZero)

		if (canBeZero != False)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)
		        return boolean
		    endif
            

		    System.Single single = netBuffer.ReadSignedSingle(numOfBits) //(Int32 numberOfBits)
		    System.Single local9 = single * 3.1415927
		    single = local9
		    single = local9
		    return Math



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteQuaternion2D(Stunlock.Network.NetBufferOut& netBuffer, Unity.Mathematics.quaternion& rotation, System.Int32 numOfBits)

		Unity.Mathematics.float3 eulerAngles = quaternionextensions.GetEulerAngles()
		System.Single local5 =  / 3.1415927

		if (local5 > 1)

		    System.String string = System.String.Format("ScaledAngle was less than -1 or greater than 1. Value: {0}", eulerAngles) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    [instruction error - managed method being called is null]

		    if (string == 0)

		        if (local5 > 1)
		        endif
                
		    endif
            

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18386E31C
            endif

		    INSN_18386E31C:
		endif
        

		if (local5 <= Infinity)
            goto INSN_18386E36A
        endif

		UnityEngine.Debug.LogError("scaledAngle is nan.") //(Object message)
		ulong local12 = 0

		INSN_18386E36A:

		UnityEngine.Debug.LogError("angle is inf.") //(Object message)
		ulong local14 = 0

		netBuffer.WriteSignedSingle(local14, numOfBits) //(Single value, Int32 numberOfBits)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static Unity.Mathematics.quaternion ReadQuaternion2D(Stunlock.Network.NetBufferIn& netBuffer, System.Int32 numOfBits)

		System.Single single = numOfBits.ReadSignedSingle()
		System.Single local4 = single * 3.1415927
		System.Single local5 = local4 * 0.5
		single = local5
		single = local5
		ulong local8 = 0
		netBuffer.m_data = local8
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteTerrainChunk(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.Terrain.TerrainChunk chunk)
		ulong local2 = 0
		if (chunk <= 39) Unity.Mathematics.int2 local5 = chunk.ChunkCoordinate
		if (local3 >= chunk) Unity.Mathematics.int2 local6 = chunk.ChunkCoordinate
		if (local5 (Unknown conditional operation) 0) System.Int32 local7 = local5.x
		if (local2 <= local5) System.Int32 local8 = local5.x

		System.Int32 int32 = netBuffer.WriteRangedInteger()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteTerrainChunkUnclamped(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.Terrain.TerrainChunk chunk)
		Unity.Mathematics.int2 local3 = chunk.ChunkCoordinate
		System.Int32 40 = 40

		System.Int32 int32 = netBuffer.WriteRangedInteger()
		Unity.Mathematics.int2 local7 = chunk.ChunkCoordinate
		System.Int32 40 = 40

		System.Int32 int322 = netBuffer.WriteRangedInteger()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static ProjectM.Terrain.TerrainChunk ReadTerrainChunk(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local2 = 0
		System.Int64 local3 = 0x640

		System.Int32 int32 = netBuffer.ReadRangedInteger(local2, local3) //(Int32 min, Int32 max)
		System.UInt64 local6 = (System.UInt64) int32 / 40
		local6 += local6
		int32 -= local6
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteChunkSceneId(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.Terrain.ChunkSceneId chunkSceneId)
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType
		ulong local3 = 0
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		System.Int32 int322 = netBuffer.WriteRangedInteger()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteChunkSceneIdUnclamped(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.Terrain.ChunkSceneId chunkSceneId)
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.WriteRangedInteger()
		System.Int32 40 = 40

		System.Int32 int322 = netBuffer.WriteRangedInteger()
		System.Int32 40 = 40

		System.Int32 int323 = netBuffer.WriteRangedInteger()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static ProjectM.Terrain.ChunkSceneId ReadChunkSceneId(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local1 = 0
		ulong local3 = 0
		System.Int32 2 = 2

		System.Int32 int32 = il2cppMethodInfo.ReadRangedInteger(local3, 2) //(Int32 min, Int32 max)
		ulong local6 = 0
		System.Int64 local7 = 0x640

		System.Int32 int322 = il2cppMethodInfo.ReadRangedInteger(local6, local7) //(Int32 min, Int32 max)
		System.UInt64 local10 = (System.UInt64) int322 / 40
		local10 += local10
		int322 -= local10
		netBuffer. = int32
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteRelativeTerrainChunk(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.Terrain.TerrainChunk chunk, ProjectM.Terrain.TerrainChunk relativeToChunk)
		System.Int64 local3 = 39
		ulong local4 = 0
		if (chunk <= local3) Unity.Mathematics.int2 local5 = chunk.ChunkCoordinate
		if (il2cppMethodInfo >= chunk) Unity.Mathematics.int2 local6 = chunk.ChunkCoordinate
		if (local5 (Unknown conditional operation) 0) System.Int32 local7 = local5.x
		if (local4 <= chunk) Unity.Mathematics.int2 local8 = chunk.ChunkCoordinate
		local7 -= relativeToChunk
		chunk -= relativeToChunk
		Unity.Mathematics.int2 local9 = relativeToChunk.ChunkCoordinate
		if (local9 <= relativeToChunk) Unity.Mathematics.int2 local10 = relativeToChunk.ChunkCoordinate
		System.Boolean local11 = local7 > 1
		System.Boolean local12 = local10 > 1

		if (local10 == 0)
		    local7 += 1
		    System.Int32 10 = 10
		    local7 += local10
		else
		    ulong local13 = 0
		    System.Int32 9 = 9
		    System.Int32 10 = 10

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local13, 10, 9) //(Int32 min, Int32 max, Int32 value)
		    System.Int64 local15 = 0x640
		endif
        
		ulong local16 = 0

		System.Int32 int322 = netBuffer.WriteRangedInteger(local16, local15, 9) //(Int32 min, Int32 max, Int32 value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteRelativeChunkSceneId(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.Terrain.ChunkSceneId chunk, ProjectM.Terrain.TerrainChunk relativeToChunk)
		ProjectM.Terrain.ChunkSceneType sceneType = chunk.SceneType

		if (sceneType == constant4)
		    ulong local5 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local5, 10, 10) //(Int32 min, Int32 max, Int32 value)
		endif
        

		ProjectM.Network.NetworkSync.WriteRelativeTerrainChunk()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static ProjectM.Terrain.TerrainChunk ReadRelativeTerrainChunk(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Terrain.TerrainChunk relativeToChunk)
		ulong local3 = 0
		System.Int32 10 = 10

		System.Int32 int32 = netBuffer.ReadRangedInteger(local3, 10) //(Int32 min, Int32 max)

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Network.NetworkSync.ReadRelativePos()
		return terrainChunk



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static ProjectM.Terrain.ChunkSceneId ReadRelativeChunkSceneId(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Terrain.TerrainChunk relativeToChunk)
		ulong local2 = 0
		ulong local4 = 0
		System.Int32 10 = 10

		System.Int32 int32 = relativeToChunk.ReadRangedInteger(local4, 10) //(Int32 min, Int32 max)

		if (int32 != 10)
		else
		    ulong local9 = 0
		    System.Int32 10 = 10

		    System.Int32 int322 = relativeToChunk.ReadRangedInteger(local9, 10) //(Int32 min, Int32 max)
		    int32 = int322
		endif
        

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Network.NetworkSync.ReadRelativePos()
		netBuffer. = local8
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static ProjectM.Terrain.TerrainChunk ReadRelativePos(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Terrain.TerrainChunk relativeToChunk, ProjectM.Network.NetworkSync/RelativeOptimizedPos relativeOptimizedPos)

		if (relativeOptimizedPos <= constant7)
		     += constant8
		    ulong local3 = 0
		     += relativeToChunk

		    [instruction error - managed method being called is null]
		     += relativeToChunk
		     += relativeToChunk
		    ulong local9 = 0
		     += relativeToChunk

		    [instruction error - managed method being called is null]
		    ulong local11 = 0
		     += relativeToChunk

		    [instruction error - managed method being called is null]

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Network.NetworkSync.ReadTerrainChunk(netBuffer) //(NetBufferIn& netBuffer)
		else

		    System.String string = System.String.Format("Should never reach here. {0}", "Should never reach here. {0}") //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		return relativeToChunk
		return relativeToChunk
		string += constant21



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteRelativeStaticTransformIndex(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.StaticTransformIndex& staticTransformIndex, ProjectM.Terrain.TerrainChunk relativeToChunk)
		System.Int32 transformIndex = staticTransformIndex.TransformIndex

		if (transformIndex > 0xFFF)

		    System.String string = System.String.Format("WriteRelativeStaticTransformIndex with a transformIndex higher ({0}) than the maximum.", transformIndex) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		  = staticTransformIndex.
		ulong local7 = 0

		if ( != 2)
            goto INSN_18386E6EA
        endif
		ulong local8 = 0

		System.Int32 int32 = netBuffer.WriteRangedInteger(local8, 10, 10) //(Int32 min, Int32 max, Int32 value)

		INSN_18386E6EA:

		ProjectM.Network.NetworkSync.WriteRelativeTerrainChunk()
		System.Int32 transformIndex2 = staticTransformIndex.TransformIndex
		ulong local12 = 0

		System.Int32 int322 = netBuffer.WriteRangedInteger(local12, 0xFFF, transformIndex2) //(Int32 min, Int32 max, Int32 value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static ProjectM.StaticTransformIndex ReadRelativeStaticTransformIndex(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Terrain.TerrainChunk relativeToChunk)
		ulong local2 = 0
		ulong local4 = 0
		System.Int32 10 = 10

		System.Int32 int32 = relativeToChunk.ReadRangedInteger(local4, 10) //(Int32 min, Int32 max)

		if (int32 != 10)
		else
		    ulong local9 = 0
		    System.Int32 10 = 10

		    System.Int32 int322 = relativeToChunk.ReadRangedInteger(local9, 10) //(Int32 min, Int32 max)
		    int32 = int322
		endif
        

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Network.NetworkSync.ReadRelativePos()
		ulong local14 = 0

		System.Int32 int323 = relativeToChunk.ReadRangedInteger(local14, 0xFFF) //(Int32 min, Int32 max)
		netBuffer.m_data = 0
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteStaticTransformIndex(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.StaticTransformIndex& staticTransformIndex)
		System.Int32 transformIndex = staticTransformIndex.TransformIndex

		if (transformIndex > 0xFFF)

		    System.String string = System.String.Format("WriteStaticTransformIndex with a transformIndex higher ({0}) than the maximum.", transformIndex) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		  = staticTransformIndex.
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.WriteRangedInteger(local7, 2, transformIndex) //(Int32 min, Int32 max, Int32 value)
		ulong local14 = 0

		System.Int32 int322 = netBuffer.WriteRangedInteger(local14, 0x640, transformIndex) //(Int32 min, Int32 max, Int32 value)
		System.Int32 transformIndex2 = staticTransformIndex.TransformIndex
		ulong local17 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local17, 0xFFF, transformIndex2) //(Int32 min, Int32 max, Int32 value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static ProjectM.StaticTransformIndex ReadStaticTransformIndex(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local1 = 0
		ulong local3 = 0
		System.Int32 2 = 2

		System.Int32 int32 = il2cppMethodInfo.ReadRangedInteger(local3, 2) //(Int32 min, Int32 max)
		ulong local6 = 0
		System.Int64 local7 = 0x640

		System.Int32 int322 = il2cppMethodInfo.ReadRangedInteger(local6, local7) //(Int32 min, Int32 max)
		System.UInt64 local11 = (System.UInt64) int322 / 40
		local11 += local11
		ulong local12 = 0
		int322 -= local11
		System.Int64 local13 = 0xFFF

		System.Int32 int323 = il2cppMethodInfo.ReadRangedInteger(local12, local13) //(Int32 min, Int32 max)
		netBuffer.m_data = 0
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteBitsUpTo64(Stunlock.Network.NetBufferOut& netBuffer, Unity.Collections.NativeBitArray& bitArray, System.Int32 srcStartIndex, System.Int32 bitCount)

		if (bitCount != 0)
		    srcStartIndex = bitCount

		    System.UInt64 bits = .GetBits(srcStartIndex, srcStartIndex) //(Int32 pos, Int32 numBits)
		    srcStartIndex = bitCount

		    netBuffer.Write(bits, srcStartIndex) //(UInt64 source, Int32 numberOfBits)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteBits(Stunlock.Network.NetBufferOut& netBuffer, Unity.Collections.NativeBitArray& bitArray, System.Int32 srcStartIndex, System.Int32 bitCount)

		if (srcStartIndex < bitCount)
		    bitCount -= srcStartIndex

		    if (srcStartIndex < bitCount)
		        bitCount += 1
		    endif
            
		    srcStartIndex = bitCount

		    System.UInt64 bits = .GetBits(srcStartIndex, srcStartIndex) //(Int32 pos, Int32 numBits)
		    srcStartIndex = bitCount

		    netBuffer.Write(bits, srcStartIndex) //(UInt64 source, Int32 numberOfBits)
		    srcStartIndex += 64
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void ReadBitsUpTo64(Stunlock.Network.NetBufferIn& netBuffer, Unity.Collections.NativeBitArray& bitArray, System.Int32 destStartIndex, System.Int32 bitCount)

		if (bitCount != 0)

		    System.UInt64 uInt64 = netBuffer.ReadUInt64(bitCount) //(Int32 numberOfBits)
		    bitCount = destStartIndex

		    bitArray.SetBits(bitCount, uInt64, bitCount) //(Int32 pos, UInt64 value, Int32 numBits)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void ReadBits(Stunlock.Network.NetBufferIn& netBuffer, Unity.Collections.NativeBitArray& bitArray, System.Int32 destStartIndex, System.Int32 bitCount)

		if (destStartIndex < bitCount)
		    bitCount -= destStartIndex
		    ulong local4 = 0

		    if (destStartIndex < bitCount)
		        bitCount += 1
		    endif
            

		    System.UInt64 uInt64 = netBuffer.ReadUInt64(bitCount) //(Int32 numberOfBits)
		    bitCount = destStartIndex

		    bitArray.SetBits(bitCount, uInt64, bitCount) //(Int32 pos, UInt64 value, Int32 numBits)
		    destStartIndex += 64
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteAssetGuid(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.AssetGuid assetGuid)

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static ProjectM.AssetGuid ReadAssetGuid(Stunlock.Network.NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		netBuffer.m_data = 0
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteLocalizationKey(Stunlock.Network.NetBufferOut& netBuffer, StunLocalization.LocalizationKey localizationKey)

		System.Boolean isEmpty = localizationKey.IsEmpty
		System.Boolean local4 = isEmpty == False

		netBuffer.Write(local4) //(Boolean value)

		if (isEmpty == False)

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static StunLocalization.LocalizationKey ReadLocalizationKey(Stunlock.Network.NetBufferIn& netBuffer)

		System.Boolean boolean = il2cppMethodInfo.ReadBoolean()

		if (boolean == False)
		    ulong local3 = 0
		else

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		endif
        
		netBuffer.m_data = boolean
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteColor32(Stunlock.Network.NetBufferOut& netBuffer, UnityEngine.Color32 color)
		System.Int32 local3 = color.rgba

		netBuffer.Write()

		netBuffer.Write(local3) //(Byte source)

		netBuffer.Write(local3) //(Byte source)

		netBuffer.Write(local3) //(Byte source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static UnityEngine.Color32 ReadColor32(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()

		System.Byte byte2 = netBuffer.ReadByte()

		System.Byte byte3 = netBuffer.ReadByte()

		System.Byte byte4 = netBuffer.ReadByte()
		return byte



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void WriteHalf(Stunlock.Network.NetBufferOut& netBuffer, Unity.Mathematics.half half)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static Unity.Mathematics.half ReadHalf(Stunlock.Network.NetBufferIn& netBuffer)

		System.UInt16 uInt16 = netBuffer.ReadUInt16()
		return uInt16



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSync
	static System.Void .cctor()
		ulong local0 = 0

		System.Int32 int32 = Stunlock.Network.NetUtility.BitsToHoldUInt(0xFFFFF) //(UInt32 value)
		. = local0
		return


