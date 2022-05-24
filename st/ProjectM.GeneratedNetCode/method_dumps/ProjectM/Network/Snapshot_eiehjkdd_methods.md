Type: Snapshot_eiehjkdd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_eiehjkdd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 14 = 14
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
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18380A23E
            endif

		    netBuffer.Write()

		    INSN_18380A23E:

		    if (item == 0)
                goto INSN_18380A28A
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_18380A28A:
		endif
        

		if (item == 0)
            goto INSN_18380A30D
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18380A30D
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_18380A30D:

		if (item == 0)
            goto INSN_18380A37E
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18380A37E
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_18380A37E:
		ulong local39 = 0

		if (item == 0)
            goto INSN_18380A5F7
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18380A5F7
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local39 > lifeTime_Duration)
            goto INSN_18380A3E6
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_18380A588
        endif

		INSN_18380A3E6:
		System.Object[] local43 = new System.Object[4]

		if (local43 == 0)
            goto INSN_18380A43A
        endif

		if (local43 == 0)
            goto INSN_18380A8FA
        endif

		INSN_18380A43A:
		local43[0] = local43

		if (local43 == 0)
            goto INSN_18380A48D
        endif

		if (local43 == 0)
            goto INSN_18380A91A
        endif

		INSN_18380A48D:
		local43[1] = local43

		if (local43 == 0)
            goto INSN_18380A4DD
        endif

		if (local43 == 0)
            goto INSN_18380A93A
        endif

		INSN_18380A4DD:
		local43[2] = local43

		if (local43 == 0)
            goto INSN_18380A52D
        endif

		if (local43 == 0)
            goto INSN_18380A95A
        endif

		INSN_18380A52D:
		local43[3] = local43

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local43) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_18380A588:
		local45 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18380A59C
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_18380A5A0
        endif

		INSN_18380A59C:

		INSN_18380A5A0:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18380A5B3
        endif

		if (local39 <= 10000)
            goto INSN_18380A5B6
        endif

		INSN_18380A5B3:
		ulong local52 = 0

		INSN_18380A5B6:
		ulong local54 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local52, local54, 10000, local55) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18380A5F7:

		if ( == 0)
            goto INSN_18380A858
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_18380A858
        endif
		System.Single script_DamageZone_SingleTarget_Shared_Radius = this.Script_DamageZone_SingleTarget_Shared_Radius

		if (local39 > script_DamageZone_SingleTarget_Shared_Radius)
            goto INSN_18380A647
        endif

		if (script_DamageZone_SingleTarget_Shared_Radius <= 100)
            goto INSN_18380A7E9
        endif

		INSN_18380A647:
		System.Object[] local59 = new System.Object[4]

		if (local59 == 0)
            goto INSN_18380A69B
        endif

		if (local59 == 0)
            goto INSN_18380A97A
        endif

		INSN_18380A69B:
		local59[0] = local59

		if (local59 == 0)
            goto INSN_18380A6EE
        endif

		if (local59 == 0)
            goto INSN_18380A9A0
        endif

		INSN_18380A6EE:
		local59[1] = local59

		if (local59 == 0)
            goto INSN_18380A73E
        endif

		if (local59 == 0)
            goto INSN_18380A9C0
        endif

		INSN_18380A73E:
		local59[2] = local59

		if (local59 == 0)
            goto INSN_18380A78E
        endif

		if (local59 == 0)
            goto INSN_18380A9E0
        endif

		INSN_18380A78E:
		local59[3] = local59

		System.String string2 = System.String.Format("Synced Float '(float)Script_DamageZone_SingleTarget_Shared_Radius' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local59) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Single script_DamageZone_SingleTarget_Shared_Radius2 = this.Script_DamageZone_SingleTarget_Shared_Radius

		INSN_18380A7E9:
		local61 = script_DamageZone_SingleTarget_Shared_Radius2

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_18380A7FD
        endif

		if (script_DamageZone_SingleTarget_Shared_Radius2 <= 100)
            goto INSN_18380A801
        endif

		INSN_18380A7FD:

		INSN_18380A801:

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_18380A814
        endif

		if (local39 <= 100)
            goto INSN_18380A817
        endif

		INSN_18380A814:
		ulong local68 = 0

		INSN_18380A817:
		ulong local70 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local68, local70, 100, local71) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18380A858:

		if ( == 0)
            goto INSN_18380A8CA
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string2 == 0)
            goto INSN_18380A8CA
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_18380A8CA:
		return
		throw new System.NullReferenceException()

		INSN_18380A8FA:

		INSN_18380A91A:

		INSN_18380A93A:

		INSN_18380A95A:

		INSN_18380A97A:

		INSN_18380A9A0:

		INSN_18380A9C0:

		INSN_18380A9E0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_eiehjkdd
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

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.Buff_Stacks = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_183809D9B
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183809D9B:

		    if (boolean3 == False)
                goto INSN_183809DCC
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_183809DCC:
		endif
        

		if (local3 == 0)
            goto INSN_183809E44
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_183809E44
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]
		ulong local31 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_183809E44:
		ulong local32 = 0

		if (local3 == 0)
            goto INSN_183809E8E
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_183809E8E
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_183809E8E:

		if (local3 == 0)
            goto INSN_183809EEB
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_183809EEB
        endif
		ulong local39 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local39, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_183809EEB:

		if ( == 0)
            goto INSN_183809F42
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_183809F42
        endif
		ulong local43 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local43, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Script_DamageZone_SingleTarget_Shared_Radius = single2

		INSN_183809F42:

		if ( == 0)
            goto INSN_183809FAE
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_183809FAE
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183809FAE:
		return


