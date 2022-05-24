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
                goto INSN_1837FF5CA
            endif
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1837FF5CA
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local21 = 0

		    if (local21 > lifeTime_Duration)
                goto INSN_1837FF39B
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_1837FF54A
            endif

		    INSN_1837FF39B:
		    System.Object[] local22 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local22 == 0)
                goto INSN_1837FF3F6
            endif

		    if (local22 == 0)
                goto INSN_1837FF5E8
            endif

		    INSN_1837FF3F6:
		    local22[0] = local22
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    if (local22 == 0)
                goto INSN_1837FF44B
            endif

		    if (local22 == 0)
                goto INSN_1837FF608
            endif

		    INSN_1837FF44B:
		    local22[1] = local22

		    if (local26 == 0)
                goto INSN_1837FF49D
            endif

		    if (local26 == 0)
                goto INSN_1837FF628
            endif

		    INSN_1837FF49D:
		    local22[2] = local26

		    if (local26 == 0)
                goto INSN_1837FF4EF
            endif

		    if (local26 == 0)
                goto INSN_1837FF648
            endif

		    INSN_1837FF4EF:
		    local22[3] = local26

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local22) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration3 = this.LifeTime_Duration

		    INSN_1837FF54A:
		    lifeTime_Duration2 = lifeTime_Duration3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1837FF55D
            endif

		    if (lifeTime_Duration3 <= 10000)
                goto INSN_1837FF560
            endif

		    INSN_1837FF55D:

		    INSN_1837FF560:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1837FF574
            endif

		    if (local21 <= 10000)
                goto INSN_1837FF577
            endif

		    INSN_1837FF574:
		    ulong local34 = 0

		    INSN_1837FF577:
		    ulong local36 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local34, local36, 10000, local37) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1837FF5CA:
		    return
		    throw new System.NullReferenceException()

		    INSN_1837FF5E8:

		    INSN_1837FF608:

		    INSN_1837FF628:

		    INSN_1837FF648:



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
                goto INSN_1837FF198
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1837FF198
            endif
		    ulong local15 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local15, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_1837FF198:
		    return


