Type: Snapshot_cdidfjjidb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cdidfjjidb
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
                goto INSN_18432A051
            endif

		    netBuffer.Write()

		    INSN_18432A051:

		    if (item == 0)
                goto INSN_18432A09D
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_18432A09D:
		endif
        

		if (item == 0)
            goto INSN_18432A120
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18432A120
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_18432A120:

		if (item == 0)
            goto INSN_18432A191
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18432A191
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_18432A191:

		if (item == 0)
            goto INSN_18432A410
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18432A410
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local43 = 0

		if (local43 > lifeTime_Duration)
            goto INSN_18432A201
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_18432A3A3
        endif

		INSN_18432A201:
		System.Object[] local44 = new System.Object[4]

		if (local44 == 0)
            goto INSN_18432A255
        endif

		if (local44 == 0)
            goto INSN_18432A5D7
        endif

		INSN_18432A255:
		local44[0] = local44

		if (local44 == 0)
            goto INSN_18432A2A8
        endif

		if (local44 == 0)
            goto INSN_18432A5F7
        endif

		INSN_18432A2A8:
		local44[1] = local44

		if (local44 == 0)
            goto INSN_18432A2F8
        endif

		if (local44 == 0)
            goto INSN_18432A617
        endif

		INSN_18432A2F8:
		local44[2] = local44

		if (local44 == 0)
            goto INSN_18432A348
        endif

		if (local44 == 0)
            goto INSN_18432A637
        endif

		INSN_18432A348:
		local44[3] = local44

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local44) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_18432A3A3:
		local46 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18432A3B6
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_18432A3B9
        endif

		INSN_18432A3B6:

		INSN_18432A3B9:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18432A3CD
        endif

		if (local43 <= 10000)
            goto INSN_18432A3D0
        endif

		INSN_18432A3CD:
		ulong local53 = 0

		INSN_18432A3D0:
		ulong local55 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local53, local55, 10000, local56) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18432A410:

		if ( == 0)
            goto INSN_18432A47B
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_18432A47B
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_18432A47B:

		if ( == 0)
            goto INSN_18432A4ED
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_18432A4ED
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_18432A4ED:

		if ( == 0)
            goto INSN_18432A5A4
        endif
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_18432A56F
        endif

		netBuffer.Write()
		System.Single single = this.TravelBuff_EndPosition.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.TravelBuff_EndPosition.z

		netBuffer.Write(single2) //(Single source)

		INSN_18432A56F:

		if (boolean2 == False)
            goto INSN_18432A5A4
        endif

		netBuffer.Write()
		System.Single single3 = this.TravelBuff_StartPosition.y

		netBuffer.Write(single3) //(Single source)
		System.Single single4 = this.TravelBuff_StartPosition.z

		netBuffer.Write(single4) //(Single source)

		INSN_18432A5A4:
		return
		throw new System.NullReferenceException()

		INSN_18432A5D7:

		INSN_18432A5F7:

		INSN_18432A617:

		INSN_18432A637:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cdidfjjidb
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
                goto INSN_184329B15
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184329B15:

		    if (boolean3 == False)
                goto INSN_184329B46
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_184329B46:
		endif
        

		if (local3 == 0)
            goto INSN_184329BC5
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_184329BC5
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184329BC5:

		if (local3 == 0)
            goto INSN_184329C09
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184329C09
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_184329C09:

		if (local3 == 0)
            goto INSN_184329C67
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184329C67
        endif
		ulong local39 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local39, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_184329C67:

		if ( == 0)
            goto INSN_184329CBC
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184329CBC
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.Rotation_Value = single2

		System.Single single3 = netBuffer.ReadFloat()
		this. = single3

		System.Single single4 = netBuffer.ReadFloat()
		this. = single4

		System.Single single5 = netBuffer.ReadFloat()
		this. = single5

		INSN_184329CBC:

		if ( == 0)
            goto INSN_184329D2C
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_184329D2C
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184329D2C:

		if ( == 0)
            goto INSN_184329DC2
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_184329D8D
        endif

		System.Single single6 = netBuffer.ReadFloat()
		this.TravelBuff_EndPosition = single6

		System.Single single7 = netBuffer.ReadFloat()
		this.TravelBuff_EndPosition.y = single7

		System.Single single8 = netBuffer.ReadFloat()
		this.TravelBuff_EndPosition.z = single8

		INSN_184329D8D:

		if (boolean10 == False)
            goto INSN_184329DC2
        endif

		System.Single single9 = netBuffer.ReadFloat()
		this.TravelBuff_StartPosition = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.TravelBuff_StartPosition.y = single10

		System.Single single11 = netBuffer.ReadFloat()
		this.TravelBuff_StartPosition.z = single11

		INSN_184329DC2:
		return


