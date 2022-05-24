Type: Snapshot_acdjighgcci


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acdjighgcci
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 9 = 9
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
		        ulong local17 = 0

		        if (local17 <= constant29)
		        endif
                
		        System.Object[] local18 = new System.Object[4]

		        if (local18 == 0)
                    goto INSN_184FB4642
                endif

		        if (local18 == 0)
                    goto INSN_184FB49A3
                endif

		        INSN_184FB4642:
		        local18[0] = local18

		        if (local18 == 0)
                    goto INSN_184FB4694
                endif

		        if (local18 == 0)
                    goto INSN_184FB49C3
                endif

		        INSN_184FB4694:
		        local18[1] = local18

		        if (local18 == 0)
                    goto INSN_184FB46E4
                endif

		        if (local18 == 0)
                    goto INSN_184FB49E3
                endif

		        INSN_184FB46E4:
		        local18[2] = local18

		        if (local18 == 0)
                    goto INSN_184FB4734
                endif

		        if (local18 == 0)
                    goto INSN_184FB4A03
                endif

		        INSN_184FB4734:
		        local18[3] = local18

		        System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local18) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184FB47A1
                endif

		        INSN_184FB47A1:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184FB47B8
                endif

		        if (local17 <= 10000)
                    goto INSN_184FB47BB
                endif

		        INSN_184FB47B8:
		        ulong local25 = 0

		        INSN_184FB47BB:
		        ulong local27 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local25, local27, 10000, local28) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_184FB489D
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184FB487D
            endif
		    System.Int32 12 = 12

		    ProjectM.Network.NetworkSync.WriteQuaternion2D()

		    INSN_184FB487D:

		    if (item == 0)
                goto INSN_184FB489D
            endif
		    System.Int32 2 = 2

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_184FB489D:

		    if (item == 0)
                goto INSN_184FB490E
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_184FB490E
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184FB490E:
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_184FB4969
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184FB4969:
		    return
		    throw new System.NullReferenceException()

		    INSN_184FB49A3:

		    INSN_184FB49C3:

		    INSN_184FB49E3:

		    INSN_184FB4A03:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acdjighgcci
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
                goto INSN_184FB432B
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184FB4312
            endif
		    System.Int32 12 = 12

		    Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		    this.RotateOverTimeData_InitialRotation = constant37

		    INSN_184FB4312:

		    if (boolean3 == False)
                goto INSN_184FB432B
            endif
		    ulong local22 = 0
		    System.Int32 2 = 2

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local22, 2) //(Int32 min, Int32 max)
		    this.RotateOverTimeData_RotationType = int32

		    INSN_184FB432B:

		    if (local3 == 0)
                goto INSN_184FB4395
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_184FB4395
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184FB4395:

		    if (local3 == 0)
                goto INSN_184FB43D5
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_184FB43D5
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Translation_Value = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single4

		    INSN_184FB43D5:
		    return


