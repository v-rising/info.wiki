Type: Snapshot_ajcejdgdjc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajcejdgdjc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 12 = 12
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
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18321997B
            endif

		    netBuffer.Write()

		    INSN_18321997B:

		    if (item == 0)
                goto INSN_1832199C7
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1832199C7:
		endif
        

		if (item == 0)
            goto INSN_183219A4A
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_183219A4A
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_183219A4A:

		if (item == 0)
            goto INSN_183219ABB
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_183219ABB
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_183219ABB:

		if (item == 0)
            goto INSN_183219D37
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_183219D37
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local41 = 0

		if (local41 > lifeTime_Duration)
            goto INSN_183219B28
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_183219CCA
        endif

		INSN_183219B28:
		System.Object[] local42 = new System.Object[4]

		if (local42 == 0)
            goto INSN_183219B7C
        endif

		if (local42 == 0)
            goto INSN_183219DD9
        endif

		INSN_183219B7C:
		local42[0] = local42

		if (local42 == 0)
            goto INSN_183219BCF
        endif

		if (local42 == 0)
            goto INSN_183219DF9
        endif

		INSN_183219BCF:
		local42[1] = local42

		if (local42 == 0)
            goto INSN_183219C1F
        endif

		if (local42 == 0)
            goto INSN_183219E19
        endif

		INSN_183219C1F:
		local42[2] = local42

		if (local42 == 0)
            goto INSN_183219C6F
        endif

		if (local42 == 0)
            goto INSN_183219E39
        endif

		INSN_183219C6F:
		local42[3] = local42

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local42) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_183219CCA:
		local44 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_183219CDD
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_183219CE0
        endif

		INSN_183219CDD:

		INSN_183219CE0:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_183219CF4
        endif

		if (local41 <= 10000)
            goto INSN_183219CF7
        endif

		INSN_183219CF4:
		ulong local51 = 0

		INSN_183219CF7:
		ulong local53 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local51, local53, 10000, local54) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183219D37:

		if ( == 0)
            goto INSN_183219DA9
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_183219DA9
        endif
		ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_183219DA9:
		return
		throw new System.NullReferenceException()

		INSN_183219DD9:

		INSN_183219DF9:

		INSN_183219E19:

		INSN_183219E39:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajcejdgdjc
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

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.Buff_Stacks = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_18321957C
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18321957C:

		    if (boolean3 == False)
                goto INSN_1832195AD
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_1832195AD:
		endif
        

		if (local3 == 0)
            goto INSN_183219628
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_183219628
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183219628:

		if (local3 == 0)
            goto INSN_183219681
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_183219681
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_183219681:

		if (local3 == 0)
            goto INSN_1832196E2
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1832196E2
        endif
		ulong local37 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local37, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_1832196E2:

		if ( == 0)
            goto INSN_183219723
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_183219723
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpellTarget_Target = networkId4

		INSN_183219723:
		return


