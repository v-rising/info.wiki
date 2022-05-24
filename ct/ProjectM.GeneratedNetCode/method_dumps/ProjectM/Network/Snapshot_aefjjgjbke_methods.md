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
                            goto INSN_18505923B
                        endif
		            endif
                    
		            local16[0] = local16

		            if (constant37 == 0)
                        goto INSN_185058EDD
                    endif

		            if (constant37 == 0)
                        goto INSN_18505925B
                    endif

		            INSN_185058EDD:
		            local16[1] = constant37

		            if (constant37 == 0)
                        goto INSN_185058F2A
                    endif

		            if (constant37 == 0)
                        goto INSN_18505927B
                    endif

		            INSN_185058F2A:
		            local16[2] = constant37

		            if (40 == 0)
                        goto INSN_185058F7B
                    endif

		            if (40 == 0)
                        goto INSN_18505929B
                    endif

		            INSN_185058F7B:
		            local16[3] = 40

		            System.String string = System.String.Format("Synced Integer '(int)CastleIsland_ChunkCoord.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local16) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        ulong local21 = 0

		        System.Int32 int32 = netBuffer.WriteRangedInteger(local21, 40, 40) //(Int32 min, Int32 max, Int32 value)
		          = this.

		        if (int32 <= 40)
                    goto INSN_1850591AA
                endif
		        System.Object[] local23 = new System.Object[4]

		        if (local23 == 0)
                    goto INSN_18505905D
                endif

		        if (local23 == 0)
                    goto INSN_1850592BB
                endif

		        INSN_18505905D:
		        local23[0] = local23
		          = this.

		        if (local23 == 0)
                    goto INSN_1850590AC
                endif

		        if (local23 == 0)
                    goto INSN_1850592DB
                endif

		        INSN_1850590AC:
		        local23[1] = local23

		        if (local23 == 0)
                    goto INSN_1850590F9
                endif

		        if (local23 == 0)
                    goto INSN_1850592FB
                endif

		        INSN_1850590F9:
		        local23[2] = local23

		        if (40 == 0)
                    goto INSN_18505914A
                endif

		        if (40 == 0)
                    goto INSN_18505931B
                endif

		        INSN_18505914A:
		        local23[3] = 40

		        System.String string2 = System.String.Format("Synced Integer '(int)CastleIsland_ChunkCoord.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local23) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string2) //(Object message)
		          = this.

		        INSN_1850591AA:
		        ulong local28 = 0

		        System.Int32 int322 = netBuffer.WriteRangedInteger(local28, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    endif
            

		    if (item == 0)
                goto INSN_185059214
            endif
		    ProjectM.Network.NetworkId castleIsland_Owner = this.CastleIsland_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleIsland_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_185059214:
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_18505923B:

		INSN_18505925B:

		INSN_18505927B:

		INSN_18505929B:

		INSN_1850592BB:

		INSN_1850592DB:

		INSN_1850592FB:

		INSN_18505931B:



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
                goto INSN_185058C76
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleIsland_Owner = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_185058C76:
		endif
        
		return


