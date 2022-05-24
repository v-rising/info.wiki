Type: Snapshot_kiighbfgg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kiighbfgg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 2) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 2 = 2

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)
		        ulong local17 = 0

		        if (local17 <= constant34)
		        endif
                
		        System.Object[] local18 = new System.Object[4]
		        ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		        if (local18 == 0)
                    goto INSN_181ED98AD
                endif

		        if (local18 == 0)
                    goto INSN_181ED9B14
                endif

		        INSN_181ED98AD:
		        local18[0] = local18

		        if (local18 == 0)
                    goto INSN_181ED9901
                endif

		        if (local18 == 0)
                    goto INSN_181ED9B34
                endif

		        INSN_181ED9901:
		        local18[1] = local18

		        if (local22 == 0)
                    goto INSN_181ED9953
                endif

		        if (local22 == 0)
                    goto INSN_181ED9B54
                endif

		        INSN_181ED9953:
		        local18[2] = local22

		        if (local22 == 0)
                    goto INSN_181ED99A5
                endif

		        if (local22 == 0)
                    goto INSN_181ED9B74
                endif

		        INSN_181ED99A5:
		        local18[3] = local22

		        System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local18) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_181ED9A12
                endif

		        INSN_181ED9A12:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_181ED9A29
                endif

		        if (local17 <= 10000)
                    goto INSN_181ED9A2C
                endif

		        INSN_181ED9A29:
		        ulong local29 = 0

		        INSN_181ED9A2C:
		        ulong local31 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local29, local31, 10000, local32) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_181ED9ADE
            endif
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_181ED9ADE
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_181ED9ADE:
		    return
		    throw new System.NullReferenceException()

		    INSN_181ED9B14:

		    INSN_181ED9B34:

		    INSN_181ED9B54:

		    INSN_181ED9B74:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kiighbfgg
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

		    if (boolean != False)
		        ulong local11 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local11, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.LifeTime_Duration = single
		    endif
            

		    if (local3 == 0)
                goto INSN_181ED9672
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_181ED9672
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_181ED9672:
		    return


