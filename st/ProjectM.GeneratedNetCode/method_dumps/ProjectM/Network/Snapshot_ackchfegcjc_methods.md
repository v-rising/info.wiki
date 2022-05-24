Type: Snapshot_ackchfegcjc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ackchfegcjc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		System.Int32 1 = 1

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

		    netBuffer.Write()

		    if (item != 0)
		        ulong local16 = 0

		        if (local16 <= constant30)
		        endif
                
		        System.Object[] local17 = new System.Object[4]
		        ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		        if (local17 == 0)
                    goto INSN_18377BFD4
                endif

		        if (local17 == 0)
                    goto INSN_18377C1C6
                endif

		        INSN_18377BFD4:
		        local17[0] = local17

		        if (local17 == 0)
                    goto INSN_18377C029
                endif

		        if (local17 == 0)
                    goto INSN_18377C1E6
                endif

		        INSN_18377C029:
		        local17[1] = local17

		        if (local21 == 0)
                    goto INSN_18377C07B
                endif

		        if (local21 == 0)
                    goto INSN_18377C206
                endif

		        INSN_18377C07B:
		        local17[2] = local21

		        if (local21 == 0)
                    goto INSN_18377C0CD
                endif

		        if (local21 == 0)
                    goto INSN_18377C226
                endif

		        INSN_18377C0CD:
		        local17[3] = local21

		        System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local17) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_18377C13B
                endif

		        INSN_18377C13B:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_18377C152
                endif

		        if (local16 <= 10000)
                    goto INSN_18377C155
                endif

		        INSN_18377C152:
		        ulong local28 = 0

		        INSN_18377C155:
		        ulong local30 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local28, local30, 10000, local31) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_18377C1C6:

		    INSN_18377C1E6:

		    INSN_18377C206:

		    INSN_18377C226:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ackchfegcjc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 1) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local10 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local10, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.LifeTime_Duration = single
		    endif
            
		    return


