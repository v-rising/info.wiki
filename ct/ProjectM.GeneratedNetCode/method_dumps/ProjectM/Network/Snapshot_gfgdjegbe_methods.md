Type: Snapshot_gfgdjegbe


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gfgdjegbe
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
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184EB03DE
            endif

		    netBuffer.Write()

		    INSN_184EB03DE:

		    if (item == 0)
                goto INSN_184EB042A
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184EB042A:
		endif
        

		if (item == 0)
            goto INSN_184EB04AD
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184EB04AD
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184EB04AD:

		if (item == 0)
            goto INSN_184EB051E
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184EB051E
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184EB051E:

		if (item == 0)
            goto INSN_184EB079A
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184EB079A
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local42 = 0

		if (local42 > lifeTime_Duration)
            goto INSN_184EB058B
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_184EB072D
        endif

		INSN_184EB058B:
		System.Object[] local43 = new System.Object[4]

		if (local43 == 0)
            goto INSN_184EB05DF
        endif

		if (local43 == 0)
            goto INSN_184EB08F3
        endif

		INSN_184EB05DF:
		local43[0] = local43

		if (local43 == 0)
            goto INSN_184EB0632
        endif

		if (local43 == 0)
            goto INSN_184EB0913
        endif

		INSN_184EB0632:
		local43[1] = local43

		if (local43 == 0)
            goto INSN_184EB0682
        endif

		if (local43 == 0)
            goto INSN_184EB0933
        endif

		INSN_184EB0682:
		local43[2] = local43

		if (local43 == 0)
            goto INSN_184EB06D2
        endif

		if (local43 == 0)
            goto INSN_184EB0953
        endif

		INSN_184EB06D2:
		local43[3] = local43

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local43) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_184EB072D:
		local45 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184EB0740
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_184EB0743
        endif

		INSN_184EB0740:

		INSN_184EB0743:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184EB0757
        endif

		if (local42 <= 10000)
            goto INSN_184EB075A
        endif

		INSN_184EB0757:
		ulong local52 = 0

		INSN_184EB075A:
		ulong local54 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local52, local54, 10000, local55) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184EB079A:

		if ( == 0)
            goto INSN_184EB080C
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_184EB080C
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_184EB080C:

		if ( == 0)
            goto INSN_184EB08C3
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_184EB088E
        endif

		netBuffer.Write()
		System.Single single = this.TravelBuff_EndPosition.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.TravelBuff_EndPosition.z

		netBuffer.Write(single2) //(Single source)

		INSN_184EB088E:

		if (boolean2 == False)
            goto INSN_184EB08C3
        endif

		netBuffer.Write()
		System.Single single3 = this.TravelBuff_StartPosition.y

		netBuffer.Write(single3) //(Single source)
		System.Single single4 = this.TravelBuff_StartPosition.z

		netBuffer.Write(single4) //(Single source)

		INSN_184EB08C3:
		return
		throw new System.NullReferenceException()

		INSN_184EB08F3:

		INSN_184EB0913:

		INSN_184EB0933:

		INSN_184EB0953:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gfgdjegbe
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
                goto INSN_184EAFF10
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184EAFF10:

		    if (boolean3 == False)
                goto INSN_184EAFF41
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_184EAFF41:
		endif
        

		if (local3 == 0)
            goto INSN_184EAFFC0
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_184EAFFC0
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EAFFC0:

		if (local3 == 0)
            goto INSN_184EB0004
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184EB0004
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_184EB0004:

		if (local3 == 0)
            goto INSN_184EB0062
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184EB0062
        endif
		ulong local38 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local38, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_184EB0062:

		if ( == 0)
            goto INSN_184EB00D2
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184EB00D2
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EB00D2:

		if ( == 0)
            goto INSN_184EB0168
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_184EB0133
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.TravelBuff_EndPosition = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.TravelBuff_EndPosition.y = single3

		System.Single single4 = netBuffer.ReadFloat()
		this.TravelBuff_EndPosition.z = single4

		INSN_184EB0133:

		if (boolean9 == False)
            goto INSN_184EB0168
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.TravelBuff_StartPosition = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.TravelBuff_StartPosition.y = single6

		System.Single single7 = netBuffer.ReadFloat()
		this.TravelBuff_StartPosition.z = single7

		INSN_184EB0168:
		return


