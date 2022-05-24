Type: Snapshot_cjfgijjddg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjfgijjddg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		System.Int32 6 = 6
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local11, 2) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 2 = 2

		    [instruction error - managed method being called is null]
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    else
		    endif
            

		    if (item == 0)
                goto INSN_184F20034
            endif
		    ProjectM.Network.NetworkId clanInviteRequest_FromUser = this.ClanInviteRequest_FromUser

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, clanInviteRequest_FromUser) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184F20034:

		    if (item == 0)
                goto INSN_184F20087
            endif
		    ProjectM.Network.NetworkId clanInviteRequest_ToUser = this.ClanInviteRequest_ToUser

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, clanInviteRequest_ToUser) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()
		endif
        

		if (item == 0)
            goto INSN_184F2032C
        endif
		System.Int32 5 = 5

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184F2032C
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local34 = 0

		if (local34 > lifeTime_Duration)
            goto INSN_184F200FD
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_184F202AC
        endif

		INSN_184F200FD:
		System.Object[] local35 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		if (local35 == 0)
            goto INSN_184F20158
        endif

		if (local35 == 0)
            goto INSN_184F2033F
        endif

		INSN_184F20158:
		local35[0] = local35
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		if (local35 == 0)
            goto INSN_184F201AD
        endif

		if (local35 == 0)
            goto INSN_184F2035F
        endif

		INSN_184F201AD:
		local35[1] = local35

		if (local39 == 0)
            goto INSN_184F201FF
        endif

		if (local39 == 0)
            goto INSN_184F2037F
        endif

		INSN_184F201FF:
		local35[2] = local39

		if (local39 == 0)
            goto INSN_184F20251
        endif

		if (local39 == 0)
            goto INSN_184F2039F
        endif

		INSN_184F20251:
		local35[3] = local39

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local35) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration3 = this.LifeTime_Duration

		INSN_184F202AC:
		lifeTime_Duration2 = lifeTime_Duration3

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184F202BF
        endif

		if (lifeTime_Duration3 <= 10000)
            goto INSN_184F202C2
        endif

		INSN_184F202BF:

		INSN_184F202C2:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184F202D6
        endif

		if (local34 <= 10000)
            goto INSN_184F202D9
        endif

		INSN_184F202D6:
		ulong local47 = 0

		INSN_184F202D9:
		ulong local49 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local47, local49, 10000, local50) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F2032C:
		return
		throw new System.NullReferenceException()

		INSN_184F2033F:

		INSN_184F2035F:

		INSN_184F2037F:

		INSN_184F2039F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjfgijjddg
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 2) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.ClanInviteRequest_ClanEntity = networkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    else
		    endif
            

		    if (boolean2 == False)
                goto INSN_184F1FCD0
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.ClanInviteRequest_FromUser = networkId2

		    [instruction error - managed method being called is null]
		    ulong local24 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F1FCD0:
		    ulong local25 = 0

		    if (boolean3 == False)
                goto INSN_184F1FD33
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.ClanInviteRequest_ToUser = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F1FD33:
		endif
        

		if (local3 == 0)
            goto INSN_184F1FDA6
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_184F1FDA6
        endif
		ulong local32 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local32, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_184F1FDA6:
		return


