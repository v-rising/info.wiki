Type: Snapshot_aefjjgjbke


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aefjjgjbke
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 3 = 3
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 1) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 1 = 1

		    [instruction error - managed method being called is null]
		    System.Int32 2 = 2

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        if (constant26 > 40)
		            System.Object[] local16 = new System.Object[4]

		            if (local16 != 0)

		                if (local16 == 0)
                            goto INSN_18391FEAB
                        endif
		            endif
                    
		            local16[0] = local16

		            if (constant37 == 0)
                        goto INSN_18391FB4D
                    endif

		            if (constant37 == 0)
                        goto INSN_18391FECB
                    endif

		            INSN_18391FB4D:
		            local16[1] = constant37

		            if (constant37 == 0)
                        goto INSN_18391FB9A
                    endif

		            if (constant37 == 0)
                        goto INSN_18391FEEB
                    endif

		            INSN_18391FB9A:
		            local16[2] = constant37

		            if (40 == 0)
                        goto INSN_18391FBEB
                    endif

		            if (40 == 0)
                        goto INSN_18391FF0B
                    endif

		            INSN_18391FBEB:
		            local16[3] = 40

		            System.String string = System.String.Format("Synced Integer '(int)CastleIsland_ChunkCoord.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local16) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        ulong local21 = 0

		        System.Int32 int32 = netBuffer.WriteRangedInteger(local21, 40, 40) //(Int32 min, Int32 max, Int32 value)
		          = this.

		        if (int32 <= 40)
                    goto INSN_18391FE1A
                endif
		        System.Object[] local23 = new System.Object[4]

		        if (local23 == 0)
                    goto INSN_18391FCCD
                endif

		        if (local23 == 0)
                    goto INSN_18391FF2B
                endif

		        INSN_18391FCCD:
		        local23[0] = local23
		          = this.

		        if (local23 == 0)
                    goto INSN_18391FD1C
                endif

		        if (local23 == 0)
                    goto INSN_18391FF4B
                endif

		        INSN_18391FD1C:
		        local23[1] = local23

		        if (local23 == 0)
                    goto INSN_18391FD69
                endif

		        if (local23 == 0)
                    goto INSN_18391FF6B
                endif

		        INSN_18391FD69:
		        local23[2] = local23

		        if (40 == 0)
                    goto INSN_18391FDBA
                endif

		        if (40 == 0)
                    goto INSN_18391FF8B
                endif

		        INSN_18391FDBA:
		        local23[3] = 40

		        System.String string2 = System.String.Format("Synced Integer '(int)CastleIsland_ChunkCoord.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local23) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string2) //(Object message)
		          = this.

		        INSN_18391FE1A:
		        ulong local28 = 0

		        System.Int32 int322 = netBuffer.WriteRangedInteger(local28, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    endif
            

		    if (item == 0)
                goto INSN_18391FE84
            endif
		    ProjectM.Network.NetworkId castleIsland_Owner = this.CastleIsland_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleIsland_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18391FE84:
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_18391FEAB:

		INSN_18391FECB:

		INSN_18391FEEB:

		INSN_18391FF0B:

		INSN_18391FF2B:

		INSN_18391FF4B:

		INSN_18391FF6B:

		INSN_18391FF8B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aefjjgjbke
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
		        ulong local13 = 0
		        System.Int32 40 = 40

		        System.Int32 int32 = netBuffer.ReadRangedInteger(local13, 40) //(Int32 min, Int32 max)
		        this.CastleIsland_ChunkCoord = int32
		        ulong local16 = 0
		        System.Int32 40 = 40

		        System.Int32 int322 = netBuffer.ReadRangedInteger(local16, 40) //(Int32 min, Int32 max)
		        this. = int322
		    endif
            

		    if (boolean2 == False)
                goto INSN_18391F8E6
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleIsland_Owner = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18391F8E6:
		endif
        
		return


