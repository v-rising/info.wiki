Type: Snapshot_acfhdekidie


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acfhdekidie
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 15 = 15
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 6) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    endif
            

		    if (item == 0)
                goto INSN_183741222
            endif
		    ProjectM.Network.NetworkId abilityOwner_AbilityGroup = this.AbilityOwner_AbilityGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityOwner_AbilityGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()
		endif
        

		if (item == 0)
            goto INSN_183741306
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (item == 0)
            goto INSN_1837412A5
        endif
		System.Byte buff_Stacks = this.Buff_Stacks

		netBuffer.Write(buff_Stacks) //(Byte source)

		INSN_1837412A5:

		if (item == 0)
            goto INSN_1837412BA
        endif

		netBuffer.Write(buff_Stacks) //(Double source)

		INSN_1837412BA:

		if (item == 0)
            goto INSN_183741306
        endif
		ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_183741306:

		if (item == 0)
            goto INSN_183741387
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_183741387
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_183741387:

		if ( == 0)
            goto INSN_1837413F9
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_1837413F9
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1837413F9:

		if ( == 0)
            goto INSN_18374166E
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_18374166E
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local53 = 0

		if (local53 > lifeTime_Duration)
            goto INSN_18374145F
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_183741601
        endif

		INSN_18374145F:
		System.Object[] local54 = new System.Object[4]

		if (local54 == 0)
            goto INSN_1837414B3
        endif

		if (local54 == 0)
            goto INSN_183741710
        endif

		INSN_1837414B3:
		local54[0] = local54

		if (local54 == 0)
            goto INSN_183741506
        endif

		if (local54 == 0)
            goto INSN_183741730
        endif

		INSN_183741506:
		local54[1] = local54

		if (local54 == 0)
            goto INSN_183741556
        endif

		if (local54 == 0)
            goto INSN_183741750
        endif

		INSN_183741556:
		local54[2] = local54

		if (local54 == 0)
            goto INSN_1837415A6
        endif

		if (local54 == 0)
            goto INSN_183741770
        endif

		INSN_1837415A6:
		local54[3] = local54

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local54) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_183741601:
		local56 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_183741614
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_183741617
        endif

		INSN_183741614:

		INSN_183741617:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18374162B
        endif

		if (local53 <= 10000)
            goto INSN_18374162E
        endif

		INSN_18374162B:
		ulong local63 = 0

		INSN_18374162E:
		ulong local65 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local63, local65, 10000, local66) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18374166E:

		if ( == 0)
            goto INSN_1837416E0
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_1837416E0
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1837416E0:
		return
		throw new System.NullReferenceException()

		INSN_183741710:

		INSN_183741730:

		INSN_183741750:

		INSN_183741770:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acfhdekidie
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 6 = 6
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 6) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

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
                goto INSN_183740D45
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityOwner_AbilityGroup = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()
		endif
        

		if (local3 == 0)
            goto INSN_183740DD6
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_183740D90
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.Buff_Stacks = byte

		INSN_183740D90:

		if (boolean4 == False)
            goto INSN_183740DA5
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_183740DA5:

		if (boolean5 == False)
            goto INSN_183740DD6
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Buff_Target = networkId3

		INSN_183740DD6:

		if (local3 == 0)
            goto INSN_183740E51
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_183740E51
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183740E51:

		if ( == 0)
            goto INSN_183740E95
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_183740E95
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId5

		INSN_183740E95:

		if ( == 0)
            goto INSN_183740EF0
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_183740EF0
        endif
		ulong local52 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local52, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_183740EF0:

		if ( == 0)
            goto INSN_183740F60
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_183740F60
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183740F60:
		return


