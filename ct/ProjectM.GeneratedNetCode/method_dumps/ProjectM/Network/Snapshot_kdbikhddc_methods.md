Type: Snapshot_kdbikhddc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kdbikhddc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		System.Int32 3 = 3
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local11, 1) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 1 = 1

		    [instruction error - managed method being called is null]
		    System.Int32 2 = 2

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)
		        ulong local18 = 0

		        if (local18 <= constant33)
		        endif
                
		        System.Object[] local19 = new System.Object[4]
		        ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		        if (local19 == 0)
                    goto INSN_184ECF150
                endif

		        if (local19 == 0)
                    goto INSN_184ECF35D
                endif

		        INSN_184ECF150:
		        local19[0] = local19

		        if (local19 == 0)
                    goto INSN_184ECF1A5
                endif

		        if (local19 == 0)
                    goto INSN_184ECF37D
                endif

		        INSN_184ECF1A5:
		        local19[1] = local19

		        if (local23 == 0)
                    goto INSN_184ECF1F7
                endif

		        if (local23 == 0)
                    goto INSN_184ECF39D
                endif

		        INSN_184ECF1F7:
		        local19[2] = local23

		        if (local23 == 0)
                    goto INSN_184ECF249
                endif

		        if (local23 == 0)
                    goto INSN_184ECF3BD
                endif

		        INSN_184ECF249:
		        local19[3] = local23

		        System.String string = System.String.Format("Synced Float '(float)StoredBlood_BloodQuality' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local19) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184ECF2B7
                endif

		        INSN_184ECF2B7:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184ECF2CE
                endif

		        if (local18 <= 100)
                    goto INSN_184ECF2D1
                endif

		        INSN_184ECF2CE:
		        ulong local30 = 0

		        INSN_184ECF2D1:
		        ulong local32 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local30, local32, 100, local33) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_184ECF324
            endif

		    netBuffer.Write()

		    INSN_184ECF324:
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_184ECF35D:

		INSN_184ECF37D:

		INSN_184ECF39D:

		INSN_184ECF3BD:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kdbikhddc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 1) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local12 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local12, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.StoredBlood_BloodQuality = single
		    endif
            

		    if (boolean2 == False)
                goto INSN_184ECEF1F
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.StoredBlood_BloodType = int32
		endif
        
		return


