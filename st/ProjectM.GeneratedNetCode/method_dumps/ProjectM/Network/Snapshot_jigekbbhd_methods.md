Type: Snapshot_jigekbbhd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_jigekbbhd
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
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 3) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)
		        ulong local18 = 0

		        if (local18 <= constant36)
		        endif
                
		        System.Object[] local19 = new System.Object[4]
		        ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		        if (local19 == 0)
                    goto INSN_183737B23
                endif

		        if (local19 == 0)
                    goto INSN_183737DE4
                endif

		        INSN_183737B23:
		        local19[0] = local19

		        if (local19 == 0)
                    goto INSN_183737B77
                endif

		        if (local19 == 0)
                    goto INSN_183737E04
                endif

		        INSN_183737B77:
		        local19[1] = local19

		        if (local23 == 0)
                    goto INSN_183737BC9
                endif

		        if (local23 == 0)
                    goto INSN_183737E24
                endif

		        INSN_183737BC9:
		        local19[2] = local23

		        if (local23 == 0)
                    goto INSN_183737C1B
                endif

		        if (local23 == 0)
                    goto INSN_183737E44
                endif

		        INSN_183737C1B:
		        local19[3] = local23

		        System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local19) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_183737C88
                endif

		        INSN_183737C88:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_183737C9F
                endif

		        if (local18 <= 10000)
                    goto INSN_183737CA2
                endif

		        INSN_183737C9F:
		        ulong local30 = 0

		        INSN_183737CA2:
		        ulong local32 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local30, local32, 10000, local33) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_183737D54
            endif
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_183737D54
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183737D54:

		    if (item == 0)
                goto INSN_183737DAF
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_183737DAF
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_183737DAF:
		    return
		    throw new System.NullReferenceException()

		    INSN_183737DE4:

		    INSN_183737E04:

		    INSN_183737E24:

		    INSN_183737E44:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_jigekbbhd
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
                goto INSN_18373788D
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_18373788D
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18373788D:

		    if (local3 == 0)
                goto INSN_1837378CD
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_1837378CD
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Translation_Value = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single4

		    INSN_1837378CD:
		    return


