Type: Snapshot_acbiddcjjid


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acbiddcjjid
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 11 = 11
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 3) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local14 = 0

		if (item != 0)
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        if (local14 <= constant28)
		        endif
                
		        System.Object[] local17 = new System.Object[4]

		        if (local17 == 0)
                    goto INSN_181BB1839
                endif

		        if (local17 == 0)
                    goto INSN_181BB1E69
                endif

		        INSN_181BB1839:
		        local17[0] = local17

		        if (local17 == 0)
                    goto INSN_181BB188B
                endif

		        if (local17 == 0)
                    goto INSN_181BB1E89
                endif

		        INSN_181BB188B:
		        local17[1] = local17

		        if (local17 == 0)
                    goto INSN_181BB18D8
                endif

		        if (local17 == 0)
                    goto INSN_181BB1EA9
                endif

		        INSN_181BB18D8:
		        local17[2] = local17

		        if (local17 == 0)
                    goto INSN_181BB1928
                endif

		        if (local17 == 0)
                    goto INSN_181BB1EC9
                endif

		        INSN_181BB1928:
		        local17[3] = local17

		        System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local17) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_181BB1996
                endif

		        INSN_181BB1996:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_181BB19AD
                endif

		        if (local14 <= 10000)
                    goto INSN_181BB19B0
                endif

		        INSN_181BB19AD:
		        ulong local24 = 0

		        INSN_181BB19B0:
		        ulong local25 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local24, local25, 10000, local26) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_181BB1D78
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()
		    System.Boolean spawnSequenceForEntity_PlayOnSelf = this.SpawnSequenceForEntity_PlayOnSelf

		    netBuffer.Write(spawnSequenceForEntity_PlayOnSelf) //(Boolean value)

		    if (item == 0)
                goto INSN_181BB1CCD
            endif
		    System.Single spawnSequenceForEntity_Scale = this.SpawnSequenceForEntity_Scale

		    if (local14 > spawnSequenceForEntity_Scale)
                goto INSN_181BB1AB7
            endif

		    if (spawnSequenceForEntity_Scale <= 100)
                goto INSN_181BB1C5E
            endif

		    INSN_181BB1AB7:
		    System.Object[] local38 = new System.Object[4]

		    if (local38 == 0)
                goto INSN_181BB1B0B
            endif

		    if (local38 == 0)
                goto INSN_181BB1EE9
            endif

		    INSN_181BB1B0B:
		    local38[0] = local38

		    if (local38 == 0)
                goto INSN_181BB1B5E
            endif

		    if (local38 == 0)
                goto INSN_181BB1F0F
            endif

		    INSN_181BB1B5E:
		    local38[1] = local38

		    if (local38 == 0)
                goto INSN_181BB1BAE
            endif

		    if (local38 == 0)
                goto INSN_181BB1F2F
            endif

		    INSN_181BB1BAE:
		    local38[2] = local38

		    if (local38 == 0)
                goto INSN_181BB1BFE
            endif

		    if (local38 == 0)
                goto INSN_181BB1F4F
            endif

		    INSN_181BB1BFE:
		    local38[3] = local38

		    System.String string2 = System.String.Format("Synced Float '(float)SpawnSequenceForEntity_Scale' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local38) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single spawnSequenceForEntity_Scale2 = this.SpawnSequenceForEntity_Scale

		    INSN_181BB1C5E:
		    local40 = spawnSequenceForEntity_Scale2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_181BB1C72
            endif

		    if (spawnSequenceForEntity_Scale2 <= 100)
                goto INSN_181BB1C76
            endif

		    INSN_181BB1C72:

		    INSN_181BB1C76:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_181BB1C89
            endif

		    if (local14 <= 100)
                goto INSN_181BB1C8C
            endif

		    INSN_181BB1C89:
		    ulong local47 = 0

		    INSN_181BB1C8C:
		    ulong local49 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local47, local49, 100, local50) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_181BB1CCD:

		    if (item == 0)
                goto INSN_181BB1D19
            endif
		    ProjectM.Network.NetworkId spawnSequenceForEntity_SecondaryTarget = this.SpawnSequenceForEntity_SecondaryTarget

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_SecondaryTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_181BB1D19:

		    if (item == 0)
                goto INSN_181BB1D2C
            endif

		    netBuffer.Write()

		    INSN_181BB1D2C:

		    if (local38 == 0)
                goto INSN_181BB1D78
            endif
		    ProjectM.Network.NetworkId spawnSequenceForEntity_Target = this.SpawnSequenceForEntity_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_181BB1D78:

		    if ( == 0)
                goto INSN_181BB1E2F
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean2) //(Boolean value)

		    netBuffer.Write(boolean2) //(Boolean value)

		    if (boolean2 == False)
                goto INSN_181BB1DFA
            endif

		    netBuffer.Write()
		    System.Single single = this.SpellMovement_StartPosition.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.SpellMovement_StartPosition.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_181BB1DFA:

		    if (boolean2 == False)
                goto INSN_181BB1E2F
            endif

		    netBuffer.Write()
		    System.Single single3 = this.SpellMovement_TargetPosition.y

		    netBuffer.Write(single3) //(Single source)
		    System.Single single4 = this.SpellMovement_TargetPosition.z

		    netBuffer.Write(single4) //(Single source)

		    INSN_181BB1E2F:
		    return
		    throw new System.NullReferenceException()

		    INSN_181BB1E69:

		    INSN_181BB1E89:

		    INSN_181BB1EA9:

		    INSN_181BB1EC9:

		    INSN_181BB1EE9:

		    INSN_181BB1F0F:

		    INSN_181BB1F2F:

		    INSN_181BB1F4F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acbiddcjjid
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 3 = 3
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 3) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local12 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local12, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.LifeTime_Duration = single
		    endif
            

		    if (local3 == 0)
                goto INSN_181BB1561
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()
		    this.SpawnSequenceForEntity_PlayOnSelf = boolean6

		    if (boolean2 == False)
                goto INSN_181BB148A
            endif
		    ulong local24 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local24, 100, 4) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.SpawnSequenceForEntity_Scale = single2

		    INSN_181BB148A:

		    if (boolean3 == False)
                goto INSN_181BB14EA
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpawnSequenceForEntity_SecondaryTarget = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_181BB14EA:

		    if (boolean4 == False)
                goto INSN_181BB14FC
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.SpawnSequenceForEntity_SequenceGuid = int32

		    INSN_181BB14FC:

		    if (boolean5 == False)
                goto INSN_181BB1561
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpawnSequenceForEntity_Target = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_181BB1561:

		    if (local3 == 0)
                goto INSN_181BB15F5
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_181BB15C3
            endif

		    System.Single single3 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition.y = single4

		    System.Single single5 = netBuffer.ReadFloat()
		    this.SpellMovement_StartPosition.z = single5

		    INSN_181BB15C3:

		    if (boolean8 == False)
                goto INSN_181BB15F5
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition.y = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this.SpellMovement_TargetPosition.z = single8

		    INSN_181BB15F5:
		    return


