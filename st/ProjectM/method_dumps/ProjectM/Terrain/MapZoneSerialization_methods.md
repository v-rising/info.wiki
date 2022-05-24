Type: MapZoneSerialization


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneSerialization
	static System.Int32 CalculateSizeBytes(ProjectM.Terrain.ChunkMapZoneAuthoring[] chunkMapZones)
		ulong local1 = 0
		System.Int32 3 = 3

		Stunlock.Network.NetBufferOut netBufferOut = ProjectM.Terrain.MapZoneSerialization.SerializeArray()
		Unity.Collections.NativeList`1<System.Byte> m_sourceList = netBufferOut.m_sourceList

		System.Int32 lengthBytes = .LengthBytes
		throw new System.MissingMethodException()
		return lengthBytes



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneSerialization
	static Stunlock.Network.NetBufferOut SerializeArray(ProjectM.Terrain.ChunkMapZoneAuthoring[] chunkMapZones, Unity.Collections.Allocator allocator)
		. = 18446744073709551614
		ulong local2 = 0
		System.Int32 104 = 104
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 1 = 1

		..ctor()
		ulong local11 = 0

		..ctor(local2, local11) //(NativeArray`1 buffer, Int32 bitsOffset)
		System.Boolean local12 =  < 256
		ulong local13 = 0

		UnityEngine.Debug.Assert(local12) //(Boolean condition)
		  = allocator.

		.Write(local13) //(Byte source)
		ulong local15 = 0

		if (local15 < )

		    System.Collections.Generic.List`1<ProjectM.Terrain.ChunkMapZoneVertexAuthoring> vertices = local15.GetVertices()
		    System.Int32 _size = vertices._size
		    System.Boolean local19 = _size < 255

		    UnityEngine.Debug.Assert(local19) //(Boolean condition)

		    ..ctor()
		    ulong local22 = 0

		    while (local22 < )

		        UnityEngine.Transform transform = vertices.transform

		        UnityEngine.Vector3 position = .position
		        System.Single single = position.z

		        .Add()
		        local22 += 1
		    endwhile
            
		    ulong local28 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator allocator)
		      = local15.

		    if (local28 > 1)
                goto INSN_184C28948
            endif
		      = local15.
		    ulong local30 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(local22, local30) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_184C28894
            endif
		    ulong local32 = 0

		    INSN_184C28894:
		      = local15.
		      = boolean.
		      = local22.
		    System.Boolean local33 = local32 < 255

		    UnityEngine.Debug.Assert(local33) //(Boolean condition)
		    ulong local35 = 0

		    while (local35 < local32)
		          = local15.
		          = boolean.
		          = boolean.

		        [instruction error - managed method being called is null]

		        .Add()
		        local35 += 1
		    endwhile
            

		    Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		    UnityEngine.Color zoneColor = .GetZoneColor()

		    UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		      = local15.
		      = local15.
		      = local15.
		      = local15.
		      = local15.

		    Unity.Collections.NativeArray`1<T> nativeArray2 = Unity.Collections.NativeList`1.op_Implicit()
		      = local15.
		    ulong local47 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(local35, local47) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_184C28A3A
            endif
		    ulong local49 = 0

		    System.Int64 workingSet = System.Environment.WorkingSet

		    INSN_184C28A3A:
		      = local15.
		      = local49.

		    System.Int32 hashCode = local49.GetHashCode()

		    ProjectM.Terrain.MapZoneSerialization.SerializeZone()
		    local7 += 1

		    .Dispose()

		    if (local28 != 0)
                goto INSN_184C28C46
            endif

		    if (local7 == 0)
                goto INSN_184C28B4B
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 492)
                goto INSN_184C28B4B
            endif

		    INSN_184C28B4B:

		    .Dispose()

		    if (local28 != 0)
                goto INSN_184C28C51
            endif

		    if (local7 == 0)
                goto INSN_184C28B9E
            endif
		    System.Int32 -1 = 4294967295

		    INSN_184C28B9E:
		    local15 += 1
		endif
        
		return constant117
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneSerialization
	static ProjectM.Terrain.MapZoneSerialization/ZoneData[] DeserializeArray(Stunlock.Network.NetBufferIn& netBuffer, Unity.Collections.Allocator allocator)
		System.Int32 local2 = allocator.value__

		System.Byte byte = netBuffer.ReadByte()
		ProjectM.Terrain.MapZoneSerialization/ZoneData[] local5 = new ProjectM.Terrain.MapZoneSerialization/ZoneData[byte]
		ulong local6 = 0

		if (byte != constant5)

		    ProjectM.Terrain.MapZoneSerialization/ZoneData zoneData = ProjectM.Terrain.MapZoneSerialization.DeserializeZone()
		    local6 += 1
		    System.Int64 local9 = local6 * 104
		    local9. = constant8
		    ProjectM.Terrain.MapZoneType zoneType = zoneData.ZoneType
		    local9. = zoneType
		      = zoneData.
		    local9. = constant8
		      = zoneData.
		    local9. = zoneType
		      = zoneData.
		    local9. = constant8
		    Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> discoverables = zoneData.Discoverables
		    local9. = discoverables
		endif
        
		return local5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneSerialization
	static System.Void SerializeZone(Stunlock.Network.NetBufferOut& netBuffer, ProjectM.Terrain.MapZoneSerialization/ZoneData data)
		  = data.
		System.Boolean local2 =  < 256
		ulong local3 = 0

		UnityEngine.Debug.Assert(local2) //(Boolean condition)

		netBuffer.Write(local3) //(Byte source)

		if ( > 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (Math != 1)

		        if (Math == 1)

		            if (Math == 1)
                        goto INSN_184C28E34
                    endif
		        else
		        endif
                

		        if (Math == 1)
                    goto INSN_184C28EE8
                endif

		        if (Math != 1)
                    goto INSN_184C28EDC
                endif

		        if (Math == 1)
                    goto INSN_184C28EE8
                endif

		        INSN_184C28EDC:

		        INSN_184C28EE8:

		        System.Int32 int32 = netBuffer.WriteVariableInt32(local3) //(Int32 value)

		        System.Int32 int322 = netBuffer.WriteVariableInt32(local3) //(Int32 value)
		         += 8

		        if (Math == 1)
		        endwhile
                
		        goto INSN_184C28DA6
                
		    endif
            
		      = data.
		    ProjectM.Terrain.MapZoneType zoneType = data.ZoneType
		      = data.
		      = data.

		    ProjectM.Network.NetworkSync.WriteColor32()
		      = data.
		      = data.
		      = data.

		    netBuffer.Write()
		      = data.
		    ProjectM.Terrain.MapZoneType zoneType2 = data.ZoneType
		      = data.
		      = data.

		    if (zoneType2 == constant48)
                goto INSN_184C290C4
            endif
		      = data.
		      = data.

		    if (zoneType2 == constant49)
                goto INSN_184C290C4
            endif
		      = data.

		    if (zoneType2 != constant50)
                goto INSN_184C29207
            endif
		      = data.

		    ProjectM.Network.NetworkSync.WriteLocalizationKey()

		    INSN_184C290C4:
		      = data.
		    ProjectM.Terrain.MapZoneType zoneType3 = data.ZoneType
		      = data.
		      = data.

		    ProjectM.Network.NetworkSync.WriteLocalizationKey()
		      = data.
		      = data.
		      = data.

		    ProjectM.Network.NetworkSync.WriteLocalizationKey()
		      = data.
		      = data.

		    ProjectM.Network.NetworkSync.WriteLocalizationKey()
		    System.Int32 m_Length = data.Discoverables.m_Length
		    System.Boolean local32 = m_Length < 256

		    UnityEngine.Debug.Assert(local32) //(Boolean condition)

		    netBuffer.Write(m_Length) //(Byte source)

		    if (m_Length <= 0)
                goto INSN_184C29207
            endif

		    netBuffer.Write()

		    if (m_Length != 0)
                goto INSN_184C291F0
            endif

		    INSN_184C29207:
		      = data.

		    netBuffer.Write()
		    ProjectM.Terrain.MapZoneType zoneType4 = data.ZoneType

		    if (zoneType4 > constant78)
                goto INSN_184C2925F
            endif

		    netBuffer.Write()

		    INSN_184C2925F:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneSerialization
	static ProjectM.Terrain.MapZoneSerialization/ZoneData DeserializeZone(Stunlock.Network.NetBufferIn& netBuffer, Unity.Collections.Allocator allocator)
		System.Int32 88 = 88

		System.Byte byte = allocator.ReadByte()
		ulong local5 = 0

		..ctor()
		ulong local8 = 0

		if (byte != constant9)

		    System.Int32 int32 = allocator.ReadVariableInt32()

		    System.Int32 int322 = allocator.ReadVariableInt32()
		    local5.m_value = 
		    local5. = 
		    local8 += 1
		endif
        

		[instruction error - managed method being called is null]

		System.Byte byte2 = allocator.ReadByte()

		if (allocator <= 1)
            goto INSN_184C2838F
        endif
		ulong local16 = 0

		if (byte2 == constant16)
            goto INSN_184C28348
        endif

		INSN_184C28348:

		StunLocalization.LocalizationKey localizationKey = ProjectM.Network.NetworkSync.ReadLocalizationKey(local5) //(NetBufferIn& netBuffer)

		INSN_184C2838F:

		StunLocalization.LocalizationKey localizationKey2 = ProjectM.Network.NetworkSync.ReadLocalizationKey()

		StunLocalization.LocalizationKey localizationKey3 = ProjectM.Network.NetworkSync.ReadLocalizationKey()

		StunLocalization.LocalizationKey localizationKey4 = ProjectM.Network.NetworkSync.ReadLocalizationKey()

		System.Byte byte3 = allocator.ReadByte()
		byte = byte3
		ulong local28 = 0

		..ctor()

		if (byte == constant32)
            goto INSN_184C28455
        endif

		[instruction error - managed method being called is null]
		local28.m_value = .ctor
		local8 += 1

		INSN_184C28455:

		System.Boolean boolean = allocator.ReadBoolean()

		if (byte2 <= constant33)
            goto INSN_184C28470
        endif

		INSN_184C28470:

		[instruction error - managed method being called is null]
		netBuffer.m_data = local5
		netBuffer.m_bitLength = constant29
		netBuffer. = 
		netBuffer. = constant29
		netBuffer. = 
		netBuffer. = local28
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneSerialization
	static System.Boolean SupportsServantMission(ProjectM.Terrain.MapZoneType zoneType)

		if (zoneType == constant1)
		    return True
		endif
        
		System.Boolean local1 = zoneType == constant3
		return local1


