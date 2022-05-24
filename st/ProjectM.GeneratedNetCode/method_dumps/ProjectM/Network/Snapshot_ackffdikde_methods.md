Type: Snapshot_ackffdikde


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ackffdikde
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 12 = 12
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		ulong local15 = 0

		if (item != 0)
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        if (local15 <= constant29)
		        endif
                
		        System.Object[] local18 = new System.Object[4]

		        if (local18 == 0)
                    goto INSN_18377E8AD
                endif

		        if (local18 == 0)
                    goto INSN_18377EEF2
                endif

		        INSN_18377E8AD:
		        local18[0] = local18

		        if (local18 == 0)
                    goto INSN_18377E8FF
                endif

		        if (local18 == 0)
                    goto INSN_18377EF12
                endif

		        INSN_18377E8FF:
		        local18[1] = local18

		        if (local18 == 0)
                    goto INSN_18377E94F
                endif

		        if (local18 == 0)
                    goto INSN_18377EF32
                endif

		        INSN_18377E94F:
		        local18[2] = local18

		        if (local18 == 0)
                    goto INSN_18377E99F
                endif

		        if (local18 == 0)
                    goto INSN_18377EF52
                endif

		        INSN_18377E99F:
		        local18[3] = local18

		        System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local18) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_18377EA0D
                endif

		        INSN_18377EA0D:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_18377EA24
                endif

		        if (local15 <= 10000)
                    goto INSN_18377EA27
                endif

		        INSN_18377EA24:
		        ulong local25 = 0

		        INSN_18377EA27:
		        ulong local27 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local25, local27, 10000, local28) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_18377EAD2
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_18377EAD2
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_18377EAD2:

		    if (item == 0)
                goto INSN_18377EE5D
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()
		    System.Boolean spawnSequenceForEntity_PlayOnSelf = this.SpawnSequenceForEntity_PlayOnSelf

		    netBuffer.Write(spawnSequenceForEntity_PlayOnSelf) //(Boolean value)

		    if (item == 0)
                goto INSN_18377EDB2
            endif
		    System.Single spawnSequenceForEntity_Scale = this.SpawnSequenceForEntity_Scale

		    if (local15 > spawnSequenceForEntity_Scale)
                goto INSN_18377EB9C
            endif

		    if (spawnSequenceForEntity_Scale <= 100)
                goto INSN_18377ED43
            endif

		    INSN_18377EB9C:
		    System.Object[] local47 = new System.Object[4]

		    if (local47 == 0)
                goto INSN_18377EBF0
            endif

		    if (local47 == 0)
                goto INSN_18377EF72
            endif

		    INSN_18377EBF0:
		    local47[0] = local47

		    if (local47 == 0)
                goto INSN_18377EC43
            endif

		    if (local47 == 0)
                goto INSN_18377EF98
            endif

		    INSN_18377EC43:
		    local47[1] = local47

		    if (local47 == 0)
                goto INSN_18377EC93
            endif

		    if (local47 == 0)
                goto INSN_18377EFB8
            endif

		    INSN_18377EC93:
		    local47[2] = local47

		    if (local47 == 0)
                goto INSN_18377ECE3
            endif

		    if (local47 == 0)
                goto INSN_18377EFD8
            endif

		    INSN_18377ECE3:
		    local47[3] = local47

		    System.String string2 = System.String.Format("Synced Float '(float)SpawnSequenceForEntity_Scale' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local47) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single spawnSequenceForEntity_Scale2 = this.SpawnSequenceForEntity_Scale

		    INSN_18377ED43:
		    local49 = spawnSequenceForEntity_Scale2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18377ED57
            endif

		    if (spawnSequenceForEntity_Scale2 <= 100)
                goto INSN_18377ED5B
            endif

		    INSN_18377ED57:

		    INSN_18377ED5B:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18377ED6E
            endif

		    if (local15 <= 100)
                goto INSN_18377ED71
            endif

		    INSN_18377ED6E:
		    ulong local56 = 0

		    INSN_18377ED71:
		    ulong local58 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local56, local58, 100, local59) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18377EDB2:

		    if (item == 0)
                goto INSN_18377EDFE
            endif
		    ProjectM.Network.NetworkId spawnSequenceForEntity_SecondaryTarget = this.SpawnSequenceForEntity_SecondaryTarget

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_SecondaryTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18377EDFE:

		    if (item == 0)
                goto INSN_18377EE11
            endif

		    netBuffer.Write()

		    INSN_18377EE11:

		    if (local47 == 0)
                goto INSN_18377EE5D
            endif
		    ProjectM.Network.NetworkId spawnSequenceForEntity_Target = this.SpawnSequenceForEntity_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_18377EE5D:

		    if ( == 0)
                goto INSN_18377EEB8
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean2) //(Boolean value)

		    if (boolean2 == False)
                goto INSN_18377EEB8
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_18377EEB8:
		    return
		    throw new System.NullReferenceException()

		    INSN_18377EEF2:

		    INSN_18377EF12:

		    INSN_18377EF32:

		    INSN_18377EF52:

		    INSN_18377EF72:

		    INSN_18377EF98:

		    INSN_18377EFB8:

		    INSN_18377EFD8:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ackffdikde
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 4) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local13 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local13, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.LifeTime_Duration = single
		    endif
            

		    if (local3 == 0)
                goto INSN_18377E495
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_18377E495
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Rotation_Value = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this. = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this. = single4

		    System.Single single5 = netBuffer.ReadFloat()
		    this. = single5

		    INSN_18377E495:

		    if (local3 == 0)
                goto INSN_18377E5FC
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.SpawnSequenceForEntity_PlayOnSelf = boolean7

		    if (boolean3 == False)
                goto INSN_18377E52A
            endif
		    ulong local35 = 0

		    System.Single single6 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local35, 100, 4) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.SpawnSequenceForEntity_Scale = single6

		    INSN_18377E52A:

		    if (boolean4 == False)
                goto INSN_18377E58A
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpawnSequenceForEntity_SecondaryTarget = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18377E58A:

		    if (boolean5 == False)
                goto INSN_18377E59C
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.SpawnSequenceForEntity_SequenceGuid = int32

		    INSN_18377E59C:

		    if (boolean6 == False)
                goto INSN_18377E5FC
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpawnSequenceForEntity_Target = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18377E5FC:

		    if (local3 == 0)
                goto INSN_18377E63C
            endif

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    if (boolean8 == False)
                goto INSN_18377E63C
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    this.Translation_Value = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single8

		    System.Single single9 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single9

		    INSN_18377E63C:
		    return


