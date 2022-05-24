Type: Snapshot_aceehcgeedj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aceehcgeedj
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
                goto INSN_1837FA7BE
            endif

		    netBuffer.Write()

		    INSN_1837FA7BE:

		    if (item == 0)
                goto INSN_1837FA80A
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1837FA80A:
		endif
        

		if (item == 0)
            goto INSN_1837FA88D
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_1837FA88D
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_1837FA88D:

		if (item == 0)
            goto INSN_1837FA8FE
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1837FA8FE
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1837FA8FE:

		if (item == 0)
            goto INSN_1837FAB7A
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1837FAB7A
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local42 = 0

		if (local42 > lifeTime_Duration)
            goto INSN_1837FA96B
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_1837FAB0D
        endif

		INSN_1837FA96B:
		System.Object[] local43 = new System.Object[4]

		if (local43 == 0)
            goto INSN_1837FA9BF
        endif

		if (local43 == 0)
            goto INSN_1837FACBF
        endif

		INSN_1837FA9BF:
		local43[0] = local43

		if (local43 == 0)
            goto INSN_1837FAA12
        endif

		if (local43 == 0)
            goto INSN_1837FACDF
        endif

		INSN_1837FAA12:
		local43[1] = local43

		if (local43 == 0)
            goto INSN_1837FAA62
        endif

		if (local43 == 0)
            goto INSN_1837FACFF
        endif

		INSN_1837FAA62:
		local43[2] = local43

		if (local43 == 0)
            goto INSN_1837FAAB2
        endif

		if (local43 == 0)
            goto INSN_1837FAD1F
        endif

		INSN_1837FAAB2:
		local43[3] = local43

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local43) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_1837FAB0D:
		local45 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1837FAB20
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_1837FAB23
        endif

		INSN_1837FAB20:

		INSN_1837FAB23:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1837FAB37
        endif

		if (local42 <= 10000)
            goto INSN_1837FAB3A
        endif

		INSN_1837FAB37:
		ulong local52 = 0

		INSN_1837FAB3A:
		ulong local54 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local52, local54, 10000, local55) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1837FAB7A:

		if ( == 0)
            goto INSN_1837FAC1D
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string == 0)
            goto INSN_1837FABFD
        endif
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteQuaternion2D()

		INSN_1837FABFD:

		if (string == 0)
            goto INSN_1837FAC1D
        endif
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_1837FAC1D:

		if ( == 0)
            goto INSN_1837FAC8F
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_1837FAC8F
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_1837FAC8F:
		return
		throw new System.NullReferenceException()

		INSN_1837FACBF:

		INSN_1837FACDF:

		INSN_1837FACFF:

		INSN_1837FAD1F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aceehcgeedj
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
                goto INSN_1837FA30D
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1837FA30D:

		    if (boolean3 == False)
                goto INSN_1837FA33E
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_1837FA33E:
		endif
        

		if (local3 == 0)
            goto INSN_1837FA3BD
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_1837FA3BD
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1837FA3BD:

		if (local3 == 0)
            goto INSN_1837FA404
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1837FA404
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_1837FA404:

		if (local3 == 0)
            goto INSN_1837FA462
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1837FA462
        endif
		ulong local38 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local38, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_1837FA462:

		if ( == 0)
            goto INSN_1837FA4DB
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_1837FA4C1
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.RotateOverTimeData_InitialRotation = constant71

		INSN_1837FA4C1:

		if (boolean8 == False)
            goto INSN_1837FA4DB
        endif
		ulong local48 = 0
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.ReadRangedInteger(local48, 2) //(Int32 min, Int32 max)
		this.RotateOverTimeData_RotationType = int32

		INSN_1837FA4DB:

		if ( == 0)
            goto INSN_1837FA54B
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_1837FA54B
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1837FA54B:
		return


