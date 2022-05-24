Type: Snapshot_ajgkhchijb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajgkhchijb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		System.Int32 8 = 8
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local11, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        .set_Item()
		    endif
            

		    if (item == 0)
                goto INSN_18321BD19
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_18321BD19
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local23 = 0

		    if (local23 > lifeTime_Duration)
                goto INSN_18321BAFC
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_18321BCAC
            endif

		    INSN_18321BAFC:
		    System.Object[] local24 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local24 == 0)
                goto INSN_18321BB58
            endif

		    if (local24 == 0)
                goto INSN_18321BE32
            endif

		    INSN_18321BB58:
		    local24[0] = local24
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    if (local24 == 0)
                goto INSN_18321BBAD
            endif

		    if (local24 == 0)
                goto INSN_18321BE52
            endif

		    INSN_18321BBAD:
		    local24[1] = local24

		    if (local28 == 0)
                goto INSN_18321BBFF
            endif

		    if (local28 == 0)
                goto INSN_18321BE72
            endif

		    INSN_18321BBFF:
		    local24[2] = local28

		    if (local28 == 0)
                goto INSN_18321BC51
            endif

		    if (local28 == 0)
                goto INSN_18321BE92
            endif

		    INSN_18321BC51:
		    local24[3] = local28

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local24) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration3 = this.LifeTime_Duration

		    INSN_18321BCAC:
		    lifeTime_Duration2 = lifeTime_Duration3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18321BCBF
            endif

		    if (lifeTime_Duration3 <= 10000)
                goto INSN_18321BCC2
            endif

		    INSN_18321BCBF:

		    INSN_18321BCC2:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18321BCD6
            endif

		    if (local23 <= 10000)
                goto INSN_18321BCD9
            endif

		    INSN_18321BCD6:
		    ulong local36 = 0

		    INSN_18321BCD9:
		    ulong local38 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local36, local38, 10000, local39) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18321BD19:

		    if (item == 0)
                goto INSN_18321BD8B
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_18321BD8B
            endif
		    ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_18321BD8B:

		    if (item == 0)
                goto INSN_18321BDFD
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_18321BDFD
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18321BDFD:
		    return
		    throw new System.NullReferenceException()

		    INSN_18321BE32:

		    INSN_18321BE52:

		    INSN_18321BE72:

		    INSN_18321BE92:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajgkhchijb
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

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.EntityOwner_Owner = networkId
		    endif
            

		    if (local3 == 0)
                goto INSN_18321B7C5
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_18321B7C5
            endif
		    ulong local17 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local17, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_18321B7C5:

		    if (local3 == 0)
                goto INSN_18321B804
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_18321B804
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpellTarget_Target = networkId2

		    INSN_18321B804:

		    if (local3 == 0)
                goto INSN_18321B86E
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_18321B86E
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18321B86E:
		    return


