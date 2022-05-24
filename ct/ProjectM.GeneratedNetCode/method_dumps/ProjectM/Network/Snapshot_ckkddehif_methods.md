Type: Snapshot_ckkddehif


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ckkddehif
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    endif
            

		    if (item == 0)
                goto INSN_184F2CF40
            endif
		    ProjectM.Network.NetworkId abilityOwner_AbilityGroup = this.AbilityOwner_AbilityGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityOwner_AbilityGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()
		endif
        

		if (item == 0)
            goto INSN_184F2D024
        endif
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (item == 0)
            goto INSN_184F2CFC3
        endif
		System.Byte buff_Stacks = this.Buff_Stacks

		netBuffer.Write(buff_Stacks) //(Byte source)

		INSN_184F2CFC3:

		if (item == 0)
            goto INSN_184F2CFD8
        endif

		netBuffer.Write(buff_Stacks) //(Double source)

		INSN_184F2CFD8:

		if (item == 0)
            goto INSN_184F2D024
        endif
		ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184F2D024:

		if (item == 0)
            goto INSN_184F2D0AD
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184F2D0AD
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_184F2D0AD:

		if ( == 0)
            goto INSN_184F2D11F
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184F2D11F
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184F2D11F:

		if ( == 0)
            goto INSN_184F2D3A7
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184F2D3A7
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local52 = 0

		if (local52 > lifeTime_Duration)
            goto INSN_184F2D185
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_184F2D327
        endif

		INSN_184F2D185:
		System.Object[] local53 = new System.Object[4]

		if (local53 == 0)
            goto INSN_184F2D1D9
        endif

		if (local53 == 0)
            goto INSN_184F2D3BB
        endif

		INSN_184F2D1D9:
		local53[0] = local53

		if (local53 == 0)
            goto INSN_184F2D22C
        endif

		if (local53 == 0)
            goto INSN_184F2D3DB
        endif

		INSN_184F2D22C:
		local53[1] = local53

		if (local53 == 0)
            goto INSN_184F2D27C
        endif

		if (local53 == 0)
            goto INSN_184F2D3FB
        endif

		INSN_184F2D27C:
		local53[2] = local53

		if (local53 == 0)
            goto INSN_184F2D2CC
        endif

		if (local53 == 0)
            goto INSN_184F2D41B
        endif

		INSN_184F2D2CC:
		local53[3] = local53

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local53) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_184F2D327:
		local55 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184F2D33A
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_184F2D33D
        endif

		INSN_184F2D33A:

		INSN_184F2D33D:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184F2D351
        endif

		if (local52 <= 10000)
            goto INSN_184F2D354
        endif

		INSN_184F2D351:
		ulong local62 = 0

		INSN_184F2D354:
		ulong local64 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local62, local64, 10000, local65) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F2D3A7:
		return
		throw new System.NullReferenceException()

		INSN_184F2D3BB:

		INSN_184F2D3DB:

		INSN_184F2D3FB:

		INSN_184F2D41B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ckkddehif
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.AbilityOwner_Ability = networkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    endif
            

		    if (boolean2 == False)
                goto INSN_184F2CAF6
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityOwner_AbilityGroup = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()
		endif
        

		if (local3 == 0)
            goto INSN_184F2CB84
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_184F2CB3E
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.Buff_Stacks = byte

		INSN_184F2CB3E:

		if (boolean4 == False)
            goto INSN_184F2CB53
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184F2CB53:

		if (boolean5 == False)
            goto INSN_184F2CB84
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Buff_Target = networkId3

		INSN_184F2CB84:

		if (local3 == 0)
            goto INSN_184F2CBFC
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184F2CBFC
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F2CBFC:

		if ( == 0)
            goto INSN_184F2CC58
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184F2CC58
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId5

		INSN_184F2CC58:

		if ( == 0)
            goto INSN_184F2CCB3
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_184F2CCB3
        endif
		ulong local51 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local51, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_184F2CCB3:
		return


