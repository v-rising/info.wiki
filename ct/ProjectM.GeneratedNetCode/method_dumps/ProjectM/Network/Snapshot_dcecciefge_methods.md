Type: Snapshot_dcecciefge


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_dcecciefge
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
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local11, 2) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 2 = 2

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184FBB5CA
            endif
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184FBB5CA
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local21 = 0

		    if (local21 > lifeTime_Duration)
                goto INSN_184FBB39B
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_184FBB54A
            endif

		    INSN_184FBB39B:
		    System.Object[] local22 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local22 == 0)
                goto INSN_184FBB3F6
            endif

		    if (local22 == 0)
                goto INSN_184FBB5E8
            endif

		    INSN_184FBB3F6:
		    local22[0] = local22
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    if (local22 == 0)
                goto INSN_184FBB44B
            endif

		    if (local22 == 0)
                goto INSN_184FBB608
            endif

		    INSN_184FBB44B:
		    local22[1] = local22

		    if (local26 == 0)
                goto INSN_184FBB49D
            endif

		    if (local26 == 0)
                goto INSN_184FBB628
            endif

		    INSN_184FBB49D:
		    local22[2] = local26

		    if (local26 == 0)
                goto INSN_184FBB4EF
            endif

		    if (local26 == 0)
                goto INSN_184FBB648
            endif

		    INSN_184FBB4EF:
		    local22[3] = local26

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local22) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration3 = this.LifeTime_Duration

		    INSN_184FBB54A:
		    lifeTime_Duration2 = lifeTime_Duration3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184FBB55D
            endif

		    if (lifeTime_Duration3 <= 10000)
                goto INSN_184FBB560
            endif

		    INSN_184FBB55D:

		    INSN_184FBB560:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184FBB574
            endif

		    if (local21 <= 10000)
                goto INSN_184FBB577
            endif

		    INSN_184FBB574:
		    ulong local34 = 0

		    INSN_184FBB577:
		    ulong local36 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local34, local36, 10000, local37) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184FBB5CA:
		    return
		    throw new System.NullReferenceException()

		    INSN_184FBB5E8:

		    INSN_184FBB608:

		    INSN_184FBB628:

		    INSN_184FBB648:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_dcecciefge
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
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

		        System.Double double = netBuffer.ReadDouble()
		    endif
            

		    if (local3 == 0)
                goto INSN_184FBB198
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184FBB198
            endif
		    ulong local15 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local15, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_184FBB198:
		    return


