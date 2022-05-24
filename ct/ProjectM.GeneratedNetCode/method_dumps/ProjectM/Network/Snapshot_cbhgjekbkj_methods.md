Type: Snapshot_cbhgjekbkj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cbhgjekbkj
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

		if (item != 0)
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        .set_Item()
		    endif
            
		    ulong local18 = 0

		    if (item == 0)
                goto INSN_184D12743
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184D12743
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration

		    if (local18 > lifeTime_Duration)
                goto INSN_184D12539
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_184D126D8
            endif

		    INSN_184D12539:
		    System.Object[] local22 = new System.Object[4]

		    if (local22 == 0)
                goto INSN_184D1258D
            endif

		    if (local22 == 0)
                goto INSN_184D12B7A
            endif

		    INSN_184D1258D:
		    local22[0] = local22

		    if (local22 == 0)
                goto INSN_184D125E0
            endif

		    if (local22 == 0)
                goto INSN_184D12B9A
            endif

		    INSN_184D125E0:
		    local22[1] = local22

		    if (local22 == 0)
                goto INSN_184D1262D
            endif

		    if (local22 == 0)
                goto INSN_184D12BBA
            endif

		    INSN_184D1262D:
		    local22[2] = local22

		    if (local22 == 0)
                goto INSN_184D1267D
            endif

		    if (local22 == 0)
                goto INSN_184D12BDA
            endif

		    INSN_184D1267D:
		    local22[3] = local22

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local22) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_184D126D8:
		    local24 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184D126EC
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_184D126F0
            endif

		    INSN_184D126EC:

		    INSN_184D126F0:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184D12703
            endif

		    if (local18 <= 10000)
                goto INSN_184D12706
            endif

		    INSN_184D12703:
		    ulong local31 = 0

		    INSN_184D12706:
		    ulong local32 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local32, 10000, local33) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184D12743:

		    if (item == 0)
                goto INSN_184D12ACE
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

		    if (string == 0)
                goto INSN_184D12A23
            endif
		    System.Single spawnSequenceForEntity_Scale = this.SpawnSequenceForEntity_Scale

		    if (local18 > spawnSequenceForEntity_Scale)
                goto INSN_184D1280D
            endif

		    if (spawnSequenceForEntity_Scale <= 100)
                goto INSN_184D129B4
            endif

		    INSN_184D1280D:
		    System.Object[] local45 = new System.Object[4]

		    if (local45 == 0)
                goto INSN_184D12861
            endif

		    if (local45 == 0)
                goto INSN_184D12BFA
            endif

		    INSN_184D12861:
		    local45[0] = local45

		    if (local45 == 0)
                goto INSN_184D128B4
            endif

		    if (local45 == 0)
                goto INSN_184D12C20
            endif

		    INSN_184D128B4:
		    local45[1] = local45

		    if (local45 == 0)
                goto INSN_184D12904
            endif

		    if (local45 == 0)
                goto INSN_184D12C40
            endif

		    INSN_184D12904:
		    local45[2] = local45

		    if (local45 == 0)
                goto INSN_184D12954
            endif

		    if (local45 == 0)
                goto INSN_184D12C60
            endif

		    INSN_184D12954:
		    local45[3] = local45

		    System.String string2 = System.String.Format("Synced Float '(float)SpawnSequenceForEntity_Scale' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local45) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single spawnSequenceForEntity_Scale2 = this.SpawnSequenceForEntity_Scale

		    INSN_184D129B4:
		    local47 = spawnSequenceForEntity_Scale2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184D129C8
            endif

		    if (spawnSequenceForEntity_Scale2 <= 100)
                goto INSN_184D129CC
            endif

		    INSN_184D129C8:

		    INSN_184D129CC:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184D129DF
            endif

		    if (local18 <= 100)
                goto INSN_184D129E2
            endif

		    INSN_184D129DF:
		    ulong local54 = 0

		    INSN_184D129E2:
		    ulong local56 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local54, local56, 100, local57) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184D12A23:

		    if (string == 0)
                goto INSN_184D12A6F
            endif
		    ProjectM.Network.NetworkId spawnSequenceForEntity_SecondaryTarget = this.SpawnSequenceForEntity_SecondaryTarget

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_SecondaryTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184D12A6F:

		    if (string == 0)
                goto INSN_184D12A82
            endif

		    netBuffer.Write()

		    INSN_184D12A82:

		    if (local45 == 0)
                goto INSN_184D12ACE
            endif
		    ProjectM.Network.NetworkId spawnSequenceForEntity_Target = this.SpawnSequenceForEntity_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184D12ACE:

		    if ( == 0)
                goto INSN_184D12B40
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean2) //(Boolean value)

		    if (boolean2 == False)
                goto INSN_184D12B40
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184D12B40:
		    return
		    throw new System.NullReferenceException()

		    INSN_184D12B7A:

		    INSN_184D12B9A:

		    INSN_184D12BBA:

		    INSN_184D12BDA:

		    INSN_184D12BFA:

		    INSN_184D12C20:

		    INSN_184D12C40:

		    INSN_184D12C60:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cbhgjekbkj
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
                goto INSN_184D120C5
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184D120C5
            endif
		    ulong local17 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local17, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_184D120C5:

		    if (local3 == 0)
                goto INSN_184D12233
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.SpawnSequenceForEntity_PlayOnSelf = boolean7

		    if (boolean3 == False)
                goto INSN_184D1215C
            endif
		    ulong local29 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local29, 100, 4) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.SpawnSequenceForEntity_Scale = single2

		    INSN_184D1215C:

		    if (boolean4 == False)
                goto INSN_184D121BC
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpawnSequenceForEntity_SecondaryTarget = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D121BC:

		    if (boolean5 == False)
                goto INSN_184D121CF
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.SpawnSequenceForEntity_SequenceGuid = int32

		    INSN_184D121CF:

		    if (boolean6 == False)
                goto INSN_184D12230
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpawnSequenceForEntity_Target = networkId3

		    [instruction error - managed method being called is null]
		    ulong local43 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D12230:
		    ulong local44 = 0

		    INSN_184D12233:

		    if (local3 == 0)
                goto INSN_184D1229D
            endif

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    if (boolean8 == False)
                goto INSN_184D1229D
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D1229D:
		    return


