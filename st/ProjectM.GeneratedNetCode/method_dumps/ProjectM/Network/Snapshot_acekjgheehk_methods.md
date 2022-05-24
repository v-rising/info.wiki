Type: Snapshot_acekjgheehk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acekjgheehk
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

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    endif
            

		    if (item == 0)
                goto INSN_1837FD3CE
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1837FD3CE
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1837FD3CE:

		    if (item == 0)
                goto INSN_1837FD64A
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1837FD64A
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local28 = 0

		    if (local28 > lifeTime_Duration)
                goto INSN_1837FD43B
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_1837FD5DD
            endif

		    INSN_1837FD43B:
		    System.Object[] local29 = new System.Object[4]

		    if (local29 == 0)
                goto INSN_1837FD48F
            endif

		    if (local29 == 0)
                goto INSN_1837FD793
            endif

		    INSN_1837FD48F:
		    local29[0] = local29

		    if (local29 == 0)
                goto INSN_1837FD4E2
            endif

		    if (local29 == 0)
                goto INSN_1837FD7B3
            endif

		    INSN_1837FD4E2:
		    local29[1] = local29

		    if (local29 == 0)
                goto INSN_1837FD532
            endif

		    if (local29 == 0)
                goto INSN_1837FD7D3
            endif

		    INSN_1837FD532:
		    local29[2] = local29

		    if (local29 == 0)
                goto INSN_1837FD582
            endif

		    if (local29 == 0)
                goto INSN_1837FD7F3
            endif

		    INSN_1837FD582:
		    local29[3] = local29

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local29) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_1837FD5DD:
		    local31 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1837FD5F0
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_1837FD5F3
            endif

		    INSN_1837FD5F0:

		    INSN_1837FD5F3:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1837FD607
            endif

		    if (local28 <= 10000)
                goto INSN_1837FD60A
            endif

		    INSN_1837FD607:
		    ulong local38 = 0

		    INSN_1837FD60A:
		    ulong local40 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local38, local40, 10000, local41) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1837FD64A:

		    if (item == 0)
                goto INSN_1837FD6EC
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_1837FD6CC
            endif
		    System.Int32 12 = 12

		    ProjectM.Network.NetworkSync.WriteQuaternion2D()

		    INSN_1837FD6CC:

		    if (string == 0)
                goto INSN_1837FD6EC
            endif
		    System.Int32 2 = 2

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_1837FD6EC:

		    if ( == 0)
                goto INSN_1837FD75E
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_1837FD75E
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1837FD75E:
		    return
		    throw new System.NullReferenceException()

		    INSN_1837FD793:

		    INSN_1837FD7B3:

		    INSN_1837FD7D3:

		    INSN_1837FD7F3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acekjgheehk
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

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.EntityCreator_Creator = networkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    endif
            

		    if (local3 == 0)
                goto INSN_1837FCFD6
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1837FCFD6
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId2

		    INSN_1837FCFD6:

		    if (local3 == 0)
                goto INSN_1837FD02B
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_1837FD02B
            endif
		    ulong local26 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local26, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_1837FD02B:

		    if (local3 == 0)
                goto INSN_1837FD0A2
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_1837FD088
            endif
		    System.Int32 12 = 12

		    Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		    this.RotateOverTimeData_InitialRotation = constant56

		    INSN_1837FD088:

		    if (boolean5 == False)
                goto INSN_1837FD0A2
            endif
		    ulong local35 = 0
		    System.Int32 2 = 2

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local35, 2) //(Int32 min, Int32 max)
		    this.RotateOverTimeData_RotationType = int32

		    INSN_1837FD0A2:

		    if ( == 0)
                goto INSN_1837FD115
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_1837FD115
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1837FD115:
		    return


