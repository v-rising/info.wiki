Type: Snapshot_acikghjjgki


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acikghjjgki
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 8 = 8
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		        ulong local18 = 0

		        if (local18 <= constant37)
		        endif
                
		        System.Object[] local19 = new System.Object[4]
		        ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		        if (local19 == 0)
                    goto INSN_184F30C04
                endif

		        if (local19 == 0)
                    goto INSN_184F30F35
                endif

		        INSN_184F30C04:
		        local19[0] = local19

		        if (local19 == 0)
                    goto INSN_184F30C58
                endif

		        if (local19 == 0)
                    goto INSN_184F30F55
                endif

		        INSN_184F30C58:
		        local19[1] = local19

		        if (local23 == 0)
                    goto INSN_184F30CAA
                endif

		        if (local23 == 0)
                    goto INSN_184F30F75
                endif

		        INSN_184F30CAA:
		        local19[2] = local23

		        if (local23 == 0)
                    goto INSN_184F30CFC
                endif

		        if (local23 == 0)
                    goto INSN_184F30F95
                endif

		        INSN_184F30CFC:
		        local19[3] = local23

		        System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local19) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184F30D69
                endif

		        INSN_184F30D69:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184F30D80
                endif

		        if (local18 <= 10000)
                    goto INSN_184F30D83
                endif

		        INSN_184F30D80:
		        ulong local30 = 0

		        INSN_184F30D83:
		        ulong local32 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local30, local32, 10000, local33) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_184F30E2E
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184F30E2E
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_184F30E2E:

		    if (item == 0)
                goto INSN_184F30EA0
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184F30EA0
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184F30EA0:

		    if (item == 0)
                goto INSN_184F30EFB
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_184F30EFB
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184F30EFB:
		    return
		    throw new System.NullReferenceException()

		    INSN_184F30F35:

		    INSN_184F30F55:

		    INSN_184F30F75:

		    INSN_184F30F95:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acikghjjgki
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
                goto INSN_184F308E5
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184F308E5
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Rotation_Value = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this. = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this. = single4

		    System.Single single5 = netBuffer.ReadFloat()
		    this. = single5

		    INSN_184F308E5:

		    if (local3 == 0)
                goto INSN_184F3094F
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_184F3094F
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F3094F:

		    if (local3 == 0)
                goto INSN_184F3098F
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_184F3098F
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.Translation_Value = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single8

		    INSN_184F3098F:
		    return


