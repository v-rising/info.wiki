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
                goto INSN_183920BEA
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_183920BEA
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local22 = 0

		    if (local22 > lifeTime_Duration)
                goto INSN_1839209DB
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_183920B7D
            endif

		    INSN_1839209DB:
		    System.Object[] local23 = new System.Object[4]

		    if (local23 == 0)
                goto INSN_183920A2F
            endif

		    if (local23 == 0)
                goto INSN_183920EF7
            endif

		    INSN_183920A2F:
		    local23[0] = local23

		    if (local23 == 0)
                goto INSN_183920A82
            endif

		    if (local23 == 0)
                goto INSN_183920F17
            endif

		    INSN_183920A82:
		    local23[1] = local23

		    if (local23 == 0)
                goto INSN_183920AD2
            endif

		    if (local23 == 0)
                goto INSN_183920F37
            endif

		    INSN_183920AD2:
		    local23[2] = local23

		    if (local23 == 0)
                goto INSN_183920B22
            endif

		    if (local23 == 0)
                goto INSN_183920F57
            endif

		    INSN_183920B22:
		    local23[3] = local23

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local23) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_183920B7D:
		    local25 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183920B90
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_183920B93
            endif

		    INSN_183920B90:

		    INSN_183920B93:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183920BA7
            endif

		    if (local22 <= 10000)
                goto INSN_183920BAA
            endif

		    INSN_183920BA7:
		    ulong local32 = 0

		    INSN_183920BAA:
		    ulong local34 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local34, 10000, local35) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183920BEA:

		    if (item == 0)
                goto INSN_183920C5B
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_183920C5B
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183920C5B:

		    if (item == 0)
                goto INSN_183920CB5
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_183920CB5
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_183920CB5:
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_183920EBD
            endif
		    System.Int32 unitLevel_Level = this.UnitLevel_Level

		    if (unitLevel_Level <= 200)
                goto INSN_183920E9A
            endif
		    System.Object[] local53 = new System.Object[4]

		    if (local53 == 0)
                goto INSN_183920D52
            endif

		    if (local53 == 0)
                goto INSN_183920F77
            endif

		    INSN_183920D52:
		    local53[0] = local53
		    System.Int32 unitLevel_Level2 = this.UnitLevel_Level

		    if (unitLevel_Level2 == 0)
                goto INSN_183920DA1
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_183920F9D
            endif

		    INSN_183920DA1:
		    local53[1] = unitLevel_Level2

		    if (unitLevel_Level2 == 0)
                goto INSN_183920DF1
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_183920FBD
            endif

		    INSN_183920DF1:
		    local53[2] = unitLevel_Level2

		    if (unitLevel_Level2 == 0)
                goto INSN_183920E3E
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_183920FDD
            endif

		    INSN_183920E3E:
		    local53[3] = unitLevel_Level2

		    System.String string2 = System.String.Format("Synced Integer '(int)UnitLevel_Level' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local53) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Int32 unitLevel_Level3 = this.UnitLevel_Level

		    INSN_183920E9A:
		    ulong local62 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local62, 200, 200) //(Int32 min, Int32 max, Int32 value)

		    INSN_183920EBD:
		    return
		    throw new System.NullReferenceException()

		    INSN_183920EF7:

		    INSN_183920F17:

		    INSN_183920F37:

		    INSN_183920F57:

		    INSN_183920F77:

		    INSN_183920F9D:

		    INSN_183920FBD:

		    INSN_183920FDD:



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
                goto INSN_183920698
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_183920698
            endif
		    ulong local19 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local19, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_183920698:

		    if (local3 == 0)
                goto INSN_183920706
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_183920706
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183920706:

		    if (local3 == 0)
                goto INSN_183920746
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_183920746
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Translation_Value = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single4

		    INSN_183920746:

		    if (local3 == 0)
                goto INSN_18392076F
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_18392076F
            endif
		    ulong local40 = 0

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local40, 200) //(Int32 min, Int32 max)
		    this.UnitLevel_Level = int322

		    INSN_18392076F:
		    return


