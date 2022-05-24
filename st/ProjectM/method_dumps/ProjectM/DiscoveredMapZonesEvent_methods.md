Type: DiscoveredMapZonesEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoveredMapZonesEvent
	static ProjectM.DiscoveredMapZonesEvent CreateEvent(Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> discoveredMapZoneElements)
		ulong local2 = 0
		ulong local7 = 0

		System.Int32 length = il2cppMethodInfo.Length
		System.Int64 local9 = 256

		if (length > local9)

		    System.Int32 length2 = il2cppMethodInfo.Length

		    System.String string = System.String.Format("DiscoveredMapZonesEvent - DiscoveredMapZoneElements.Length: {0} is greater than max value: {1}", length2, local11) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        

		System.Int32 length3 = il2cppMethodInfo.Length

		..ctor()
		ulong local19 = 0
		ulong local21 = 0

		..ctor(local2, local21) //(NativeArray`1 buffer, Int32 bitsOffset)
		ulong local22 = 0

		System.Int32 int32 = .WriteRangedInteger(local22, local9, local9) //(Int32 min, Int32 max, Int32 value)

		while (local7 < local9)

		    T item = .Item

		    ProjectM.Network.NetworkSync.WriteTerrainChunk()

		    T item2 = .Item
		      = .

		    .Write()
		    local7 += 1
		endwhile
        

		System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<System.Byte>(local2) //(NativeArray`1 nativeArray)

		System.Int32 lengthBytes = .LengthBytes

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()

		System.Int32 lengthBytes2 = .LengthBytes
		throw new System.MissingMethodException()

		if (local35 != 0)
            goto INSN_1849D48D1
        endif

		if (local35 != 0)
            goto INSN_1849D4830
        endif
		return constant51

		INSN_1849D48D1:



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoveredMapZonesEvent
	static System.Void ReadEvent(ProjectM.DiscoveredMapZonesEvent& discoveredMapZonesEvent, Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> discoveredMapZoneElements)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 1 = 1
		System.Int32 3 = 3

		..ctor(608, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		if (constant12 > 0)
		    local3.m_value = local2
		    local3 += 1
		    System.Int32 1 = 1
		endif
        
		ulong local5 = 0

		..ctor(local2, local3, local5) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)
		ulong local7 = 0

		System.Int32 int32 = .ReadRangedInteger(local7, 256) //(Int32 min, Int32 max)

		while (local3 < int32)

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Network.NetworkSync.ReadTerrainChunk(local2) //(NetBufferIn& netBuffer)

		    System.Byte byte = .ReadByte()

		    System.Int32 int322 = discoveredMapZoneElements.Add(local2) //(T elem)
		    local3 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local14 != 0)
            goto INSN_1849D4B27
        endif
		return

		INSN_1849D4B27:



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoveredMapZonesEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		ulong local2 = 0
		ulong local3 = 0

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		if (constant3 > local2)

		    netBuffer.Write(local3) //(Byte source)
		    local2 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DiscoveredMapZonesEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local3 = 0

		System.Int32 int32 = netBuffer.ReadRangedInteger(local3, 608) //(Int32 min, Int32 max)
		ulong local5 = 0
		this.MapZoneDataLength = int32

		if (int32 > 0)

		    System.Byte byte = netBuffer.ReadByte()
		    this.MapZoneData = byte
		    local5 += 1
		endif
        
		return


