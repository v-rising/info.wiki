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
                goto INSN_184FC623E
            endif

		    netBuffer.Write()

		    INSN_184FC623E:

		    if (item == 0)
                goto INSN_184FC628A
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184FC628A:
		endif
        

		if (item == 0)
            goto INSN_184FC630D
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184FC630D
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184FC630D:

		if (item == 0)
            goto INSN_184FC637E
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184FC637E
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184FC637E:
		ulong local39 = 0

		if (item == 0)
            goto INSN_184FC65F7
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184FC65F7
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local39 > lifeTime_Duration)
            goto INSN_184FC63E6
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_184FC6588
        endif

		INSN_184FC63E6:
		System.Object[] local43 = new System.Object[4]

		if (local43 == 0)
            goto INSN_184FC643A
        endif

		if (local43 == 0)
            goto INSN_184FC68FA
        endif

		INSN_184FC643A:
		local43[0] = local43

		if (local43 == 0)
            goto INSN_184FC648D
        endif

		if (local43 == 0)
            goto INSN_184FC691A
        endif

		INSN_184FC648D:
		local43[1] = local43

		if (local43 == 0)
            goto INSN_184FC64DD
        endif

		if (local43 == 0)
            goto INSN_184FC693A
        endif

		INSN_184FC64DD:
		local43[2] = local43

		if (local43 == 0)
            goto INSN_184FC652D
        endif

		if (local43 == 0)
            goto INSN_184FC695A
        endif

		INSN_184FC652D:
		local43[3] = local43

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local43) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_184FC6588:
		local45 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184FC659C
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_184FC65A0
        endif

		INSN_184FC659C:

		INSN_184FC65A0:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184FC65B3
        endif

		if (local39 <= 10000)
            goto INSN_184FC65B6
        endif

		INSN_184FC65B3:
		ulong local52 = 0

		INSN_184FC65B6:
		ulong local54 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local52, local54, 10000, local55) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184FC65F7:

		if ( == 0)
            goto INSN_184FC6858
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_184FC6858
        endif
		System.Single script_DamageZone_SingleTarget_Shared_Radius = this.Script_DamageZone_SingleTarget_Shared_Radius

		if (local39 > script_DamageZone_SingleTarget_Shared_Radius)
            goto INSN_184FC6647
        endif

		if (script_DamageZone_SingleTarget_Shared_Radius <= 100)
            goto INSN_184FC67E9
        endif

		INSN_184FC6647:
		System.Object[] local59 = new System.Object[4]

		if (local59 == 0)
            goto INSN_184FC669B
        endif

		if (local59 == 0)
            goto INSN_184FC697A
        endif

		INSN_184FC669B:
		local59[0] = local59

		if (local59 == 0)
            goto INSN_184FC66EE
        endif

		if (local59 == 0)
            goto INSN_184FC69A0
        endif

		INSN_184FC66EE:
		local59[1] = local59

		if (local59 == 0)
            goto INSN_184FC673E
        endif

		if (local59 == 0)
            goto INSN_184FC69C0
        endif

		INSN_184FC673E:
		local59[2] = local59

		if (local59 == 0)
            goto INSN_184FC678E
        endif

		if (local59 == 0)
            goto INSN_184FC69E0
        endif

		INSN_184FC678E:
		local59[3] = local59

		System.String string2 = System.String.Format("Synced Float '(float)Script_DamageZone_SingleTarget_Shared_Radius' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local59) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Single script_DamageZone_SingleTarget_Shared_Radius2 = this.Script_DamageZone_SingleTarget_Shared_Radius

		INSN_184FC67E9:
		local61 = script_DamageZone_SingleTarget_Shared_Radius2

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_184FC67FD
        endif

		if (script_DamageZone_SingleTarget_Shared_Radius2 <= 100)
            goto INSN_184FC6801
        endif

		INSN_184FC67FD:

		INSN_184FC6801:

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_184FC6814
        endif

		if (local39 <= 100)
            goto INSN_184FC6817
        endif

		INSN_184FC6814:
		ulong local68 = 0

		INSN_184FC6817:
		ulong local70 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local68, local70, 100, local71) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184FC6858:

		if ( == 0)
            goto INSN_184FC68CA
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string2 == 0)
            goto INSN_184FC68CA
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_184FC68CA:
		return
		throw new System.NullReferenceException()

		INSN_184FC68FA:

		INSN_184FC691A:

		INSN_184FC693A:

		INSN_184FC695A:

		INSN_184FC697A:

		INSN_184FC69A0:

		INSN_184FC69C0:

		INSN_184FC69E0:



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
                goto INSN_184FC5D9B
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184FC5D9B:

		    if (boolean3 == False)
                goto INSN_184FC5DCC
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_184FC5DCC:
		endif
        

		if (local3 == 0)
            goto INSN_184FC5E44
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_184FC5E44
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]
		ulong local31 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_184FC5E44:
		ulong local32 = 0

		if (local3 == 0)
            goto INSN_184FC5E8E
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184FC5E8E
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_184FC5E8E:

		if (local3 == 0)
            goto INSN_184FC5EEB
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184FC5EEB
        endif
		ulong local39 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local39, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_184FC5EEB:

		if ( == 0)
            goto INSN_184FC5F42
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184FC5F42
        endif
		ulong local43 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local43, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Script_DamageZone_SingleTarget_Shared_Radius = single2

		INSN_184FC5F42:

		if ( == 0)
            goto INSN_184FC5FAE
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_184FC5FAE
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184FC5FAE:
		return


