Type: Snapshot_achdjgjdgkk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_achdjgjdgkk
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 7 = 7
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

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
		        ulong local17 = 0

		        if (local17 <= constant35)
		        endif
                
		        System.Object[] local18 = new System.Object[4]
		        ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		        if (local18 == 0)
                    goto INSN_182FBF08F
                endif

		        if (local18 == 0)
                    goto INSN_182FBF392
                endif

		        INSN_182FBF08F:
		        local18[0] = local18

		        if (local18 == 0)
                    goto INSN_182FBF0E3
                endif

		        if (local18 == 0)
                    goto INSN_182FBF3B2
                endif

		        INSN_182FBF0E3:
		        local18[1] = local18

		        if (local21 == 0)
                    goto INSN_182FBF132
                endif

		        if (local21 == 0)
                    goto INSN_182FBF3D2
                endif

		        INSN_182FBF132:
		        local18[2] = local21

		        if (local21 == 0)
                    goto INSN_182FBF184
                endif

		        if (local21 == 0)
                    goto INSN_182FBF3F2
                endif

		        INSN_182FBF184:
		        local18[3] = local21

		        System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local18) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_182FBF1F1
                endif

		        INSN_182FBF1F1:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_182FBF208
                endif

		        if (local17 <= 10000)
                    goto INSN_182FBF20B
                endif

		        INSN_182FBF208:
		        ulong local28 = 0

		        INSN_182FBF20B:
		        ulong local29 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local28, local29, 10000, local30) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_182FBF2E6
            endif
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_182FBF2CA
            endif
		    System.Int32 12 = 12

		    ProjectM.Network.NetworkSync.WriteQuaternion2D()

		    INSN_182FBF2CA:

		    if (item == 0)
                goto INSN_182FBF2E6
            endif
		    System.Int32 2 = 2

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_182FBF2E6:

		    if (item == 0)
                goto INSN_182FBF358
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_182FBF358
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_182FBF358:
		    return
		    throw new System.NullReferenceException()

		    INSN_182FBF392:

		    INSN_182FBF3B2:

		    INSN_182FBF3D2:

		    INSN_182FBF3F2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_achdjgjdgkk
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
                goto INSN_182FBEDC7
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_182FBEDAE
            endif
		    System.Int32 12 = 12

		    Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		    this.RotateOverTimeData_InitialRotation = constant35

		    INSN_182FBEDAE:

		    if (boolean3 == False)
                goto INSN_182FBEDC7
            endif
		    ulong local21 = 0
		    System.Int32 2 = 2

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local21, 2) //(Int32 min, Int32 max)
		    this.RotateOverTimeData_RotationType = int32

		    INSN_182FBEDC7:

		    if (local3 == 0)
                goto INSN_182FBEE31
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_182FBEE31
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182FBEE31:
		    return


