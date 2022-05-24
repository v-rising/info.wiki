Type: Snapshot_aehjcdjkif


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aehjcdjkif
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 10 = 10
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)
		          = this.

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_185059F7A
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_185059F7A
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local22 = 0

		    if (local22 > lifeTime_Duration)
                goto INSN_185059D6B
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_185059F0D
            endif

		    INSN_185059D6B:
		    System.Object[] local23 = new System.Object[4]

		    if (local23 == 0)
                goto INSN_185059DBF
            endif

		    if (local23 == 0)
                goto INSN_18505A287
            endif

		    INSN_185059DBF:
		    local23[0] = local23

		    if (local23 == 0)
                goto INSN_185059E12
            endif

		    if (local23 == 0)
                goto INSN_18505A2A7
            endif

		    INSN_185059E12:
		    local23[1] = local23

		    if (local23 == 0)
                goto INSN_185059E62
            endif

		    if (local23 == 0)
                goto INSN_18505A2C7
            endif

		    INSN_185059E62:
		    local23[2] = local23

		    if (local23 == 0)
                goto INSN_185059EB2
            endif

		    if (local23 == 0)
                goto INSN_18505A2E7
            endif

		    INSN_185059EB2:
		    local23[3] = local23

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local23) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_185059F0D:
		    local25 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_185059F20
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_185059F23
            endif

		    INSN_185059F20:

		    INSN_185059F23:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_185059F37
            endif

		    if (local22 <= 10000)
                goto INSN_185059F3A
            endif

		    INSN_185059F37:
		    ulong local32 = 0

		    INSN_185059F3A:
		    ulong local34 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local34, 10000, local35) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_185059F7A:

		    if (item == 0)
                goto INSN_185059FEB
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_185059FEB
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_185059FEB:

		    if (item == 0)
                goto INSN_18505A045
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_18505A045
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_18505A045:
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_18505A24D
            endif
		    System.Int32 unitLevel_Level = this.UnitLevel_Level

		    if (unitLevel_Level <= 200)
                goto INSN_18505A22A
            endif
		    System.Object[] local53 = new System.Object[4]

		    if (local53 == 0)
                goto INSN_18505A0E2
            endif

		    if (local53 == 0)
                goto INSN_18505A307
            endif

		    INSN_18505A0E2:
		    local53[0] = local53
		    System.Int32 unitLevel_Level2 = this.UnitLevel_Level

		    if (unitLevel_Level2 == 0)
                goto INSN_18505A131
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_18505A32D
            endif

		    INSN_18505A131:
		    local53[1] = unitLevel_Level2

		    if (unitLevel_Level2 == 0)
                goto INSN_18505A181
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_18505A34D
            endif

		    INSN_18505A181:
		    local53[2] = unitLevel_Level2

		    if (unitLevel_Level2 == 0)
                goto INSN_18505A1CE
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_18505A36D
            endif

		    INSN_18505A1CE:
		    local53[3] = unitLevel_Level2

		    System.String string2 = System.String.Format("Synced Integer '(int)UnitLevel_Level' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local53) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Int32 unitLevel_Level3 = this.UnitLevel_Level

		    INSN_18505A22A:
		    ulong local62 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local62, 200, 200) //(Int32 min, Int32 max, Int32 value)

		    INSN_18505A24D:
		    return
		    throw new System.NullReferenceException()

		    INSN_18505A287:

		    INSN_18505A2A7:

		    INSN_18505A2C7:

		    INSN_18505A2E7:

		    INSN_18505A307:

		    INSN_18505A32D:

		    INSN_18505A34D:

		    INSN_18505A36D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aehjcdjkif
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Int32 int32 = netBuffer.ReadInt32()

		        [instruction error - managed method being called is null]
		          = int32.
		        this. = 0
		    endif
            

		    if (local3 == 0)
                goto INSN_185059A28
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_185059A28
            endif
		    ulong local19 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local19, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_185059A28:

		    if (local3 == 0)
                goto INSN_185059A96
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_185059A96
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_185059A96:

		    if (local3 == 0)
                goto INSN_185059AD6
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_185059AD6
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Translation_Value = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single4

		    INSN_185059AD6:

		    if (local3 == 0)
                goto INSN_185059AFF
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_185059AFF
            endif
		    ulong local40 = 0

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local40, 200) //(Int32 min, Int32 max)
		    this.UnitLevel_Level = int322

		    INSN_185059AFF:
		    return


