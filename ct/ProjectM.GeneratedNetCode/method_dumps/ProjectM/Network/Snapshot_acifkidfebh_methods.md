Type: Snapshot_acifkidfebh


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acifkidfebh
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 17 = 17
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 7) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 6 = 6

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_1848BEB51
            endif

		    netBuffer.Write()

		    INSN_1848BEB51:

		    if (item == 0)
                goto INSN_1848BEB9D
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1848BEB9D:
		endif
        

		if (item == 0)
            goto INSN_1848BEC20
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_1848BEC20
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_1848BEC20:

		if (item == 0)
            goto INSN_1848BEC91
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1848BEC91
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1848BEC91:

		if (item == 0)
            goto INSN_1848BEF10
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1848BEF10
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local43 = 0

		if (local43 > lifeTime_Duration)
            goto INSN_1848BED01
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_1848BEEA3
        endif

		INSN_1848BED01:
		System.Object[] local44 = new System.Object[4]

		if (local44 == 0)
            goto INSN_1848BED55
        endif

		if (local44 == 0)
            goto INSN_1848BF0F5
        endif

		INSN_1848BED55:
		local44[0] = local44

		if (local44 == 0)
            goto INSN_1848BEDA8
        endif

		if (local44 == 0)
            goto INSN_1848BF115
        endif

		INSN_1848BEDA8:
		local44[1] = local44

		if (local44 == 0)
            goto INSN_1848BEDF8
        endif

		if (local44 == 0)
            goto INSN_1848BF135
        endif

		INSN_1848BEDF8:
		local44[2] = local44

		if (local44 == 0)
            goto INSN_1848BEE48
        endif

		if (local44 == 0)
            goto INSN_1848BF155
        endif

		INSN_1848BEE48:
		local44[3] = local44

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local44) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_1848BEEA3:
		local46 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1848BEEB6
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_1848BEEB9
        endif

		INSN_1848BEEB6:

		INSN_1848BEEB9:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1848BEECD
        endif

		if (local43 <= 10000)
            goto INSN_1848BEED0
        endif

		INSN_1848BEECD:
		ulong local53 = 0

		INSN_1848BEED0:
		ulong local55 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local53, local55, 10000, local56) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1848BEF10:

		if ( == 0)
            goto INSN_1848BEF82
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_1848BEF82
        endif
		ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1848BEF82:

		if ( == 0)
            goto INSN_1848BEFF4
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_1848BEFF4
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_1848BEFF4:

		if ( == 0)
            goto INSN_1848BF0C2
        endif
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_1848BF076
        endif

		netBuffer.Write()
		System.Single single = this.TravelToTarget_EndPositionTarget.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.TravelToTarget_EndPositionTarget.z

		netBuffer.Write(single2) //(Single source)

		INSN_1848BF076:

		if (boolean2 == False)
            goto INSN_1848BF0C2
        endif
		ProjectM.Network.NetworkId travelToTarget_Target = this.TravelToTarget_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, travelToTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_1848BF0C2:
		return
		throw new System.NullReferenceException()

		INSN_1848BF0F5:

		INSN_1848BF115:

		INSN_1848BF135:

		INSN_1848BF155:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acifkidfebh
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 7 = 7
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 7) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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
		System.Int32 6 = 6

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
                goto INSN_1848BE610
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1848BE610:

		    if (boolean3 == False)
                goto INSN_1848BE641
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_1848BE641:
		endif
        

		if (local3 == 0)
            goto INSN_1848BE6B9
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_1848BE6B9
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]
		ulong local32 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_1848BE6B9:
		ulong local33 = 0

		if (local3 == 0)
            goto INSN_1848BE703
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1848BE703
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_1848BE703:

		if (local3 == 0)
            goto INSN_1848BE760
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1848BE760
        endif
		ulong local40 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local40, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_1848BE760:

		if ( == 0)
            goto INSN_1848BE7A1
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_1848BE7A1
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpellTarget_Target = networkId4

		INSN_1848BE7A1:

		if ( == 0)
            goto INSN_1848BE80D
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_1848BE80D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1848BE80D:

		if ( == 0)
            goto INSN_1848BE8C2
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_1848BE866
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.TravelToTarget_EndPositionTarget = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.TravelToTarget_EndPositionTarget.y = single3

		System.Single single4 = netBuffer.ReadFloat()
		this.TravelToTarget_EndPositionTarget.z = single4

		INSN_1848BE866:

		if (boolean10 == False)
            goto INSN_1848BE8C2
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.TravelToTarget_Target = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1848BE8C2:
		return


