Type: Snapshot_acegbdcgkdf


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acegbdcgkdf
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
                goto INSN_1837FB401
            endif

		    netBuffer.Write()

		    INSN_1837FB401:

		    if (item == 0)
                goto INSN_1837FB44D
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1837FB44D:
		endif
        

		if (item == 0)
            goto INSN_1837FB4D0
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_1837FB4D0
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_1837FB4D0:

		if (item == 0)
            goto INSN_1837FB541
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1837FB541
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1837FB541:

		if (item == 0)
            goto INSN_1837FB5FF
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1837FB5CA
        endif

		netBuffer.Write()
		System.Single single = this.JumpFromCliffsTravelBuff_EndPosition.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.JumpFromCliffsTravelBuff_EndPosition.z

		netBuffer.Write(single2) //(Single source)

		INSN_1837FB5CA:

		if (boolean == False)
            goto INSN_1837FB5FF
        endif

		netBuffer.Write()
		System.Single single3 = this.JumpFromCliffsTravelBuff_StartPositionServer.y

		netBuffer.Write(single3) //(Single source)
		System.Single single4 = this.JumpFromCliffsTravelBuff_StartPositionServer.z

		netBuffer.Write(single4) //(Single source)

		INSN_1837FB5FF:

		if ( == 0)
            goto INSN_1837FB877
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1837FB877
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local59 = 0

		if (local59 > lifeTime_Duration)
            goto INSN_1837FB668
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_1837FB80A
        endif

		INSN_1837FB668:
		System.Object[] local60 = new System.Object[4]

		if (local60 == 0)
            goto INSN_1837FB6BC
        endif

		if (local60 == 0)
            goto INSN_1837FB987
        endif

		INSN_1837FB6BC:
		local60[0] = local60

		if (local60 == 0)
            goto INSN_1837FB70F
        endif

		if (local60 == 0)
            goto INSN_1837FB9A7
        endif

		INSN_1837FB70F:
		local60[1] = local60

		if (local60 == 0)
            goto INSN_1837FB75F
        endif

		if (local60 == 0)
            goto INSN_1837FB9C7
        endif

		INSN_1837FB75F:
		local60[2] = local60

		if (local60 == 0)
            goto INSN_1837FB7AF
        endif

		if (local60 == 0)
            goto INSN_1837FB9E7
        endif

		INSN_1837FB7AF:
		local60[3] = local60

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local60) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_1837FB80A:
		local62 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1837FB81D
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_1837FB820
        endif

		INSN_1837FB81D:

		INSN_1837FB820:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1837FB834
        endif

		if (local59 <= 10000)
            goto INSN_1837FB837
        endif

		INSN_1837FB834:
		ulong local69 = 0

		INSN_1837FB837:
		ulong local71 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local69, local71, 10000, local72) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1837FB877:

		if ( == 0)
            goto INSN_1837FB8E2
        endif
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_1837FB8E2
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_1837FB8E2:

		if ( == 0)
            goto INSN_1837FB954
        endif
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_1837FB954
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_1837FB954:
		return
		throw new System.NullReferenceException()

		INSN_1837FB987:

		INSN_1837FB9A7:

		INSN_1837FB9C7:

		INSN_1837FB9E7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acegbdcgkdf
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
                goto INSN_1837FAED2
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1837FAED2:

		    if (boolean3 == False)
                goto INSN_1837FAF03
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_1837FAF03:
		endif
        

		if (local3 == 0)
            goto INSN_1837FAF82
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_1837FAF82
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1837FAF82:

		if (local3 == 0)
            goto INSN_1837FAFC9
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1837FAFC9
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_1837FAFC9:

		if (local3 == 0)
            goto INSN_1837FB05A
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1837FB025
        endif

		System.Single single = netBuffer.ReadFloat()
		this.JumpFromCliffsTravelBuff_EndPosition = single

		System.Single single2 = netBuffer.ReadFloat()
		this.JumpFromCliffsTravelBuff_EndPosition.y = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.JumpFromCliffsTravelBuff_EndPosition.z = single3

		INSN_1837FB025:

		if (boolean7 == False)
            goto INSN_1837FB05A
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.JumpFromCliffsTravelBuff_StartPositionServer = single4

		System.Single single5 = netBuffer.ReadFloat()
		this.JumpFromCliffsTravelBuff_StartPositionServer.y = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.JumpFromCliffsTravelBuff_StartPositionServer.z = single6

		INSN_1837FB05A:

		if ( == 0)
            goto INSN_1837FB0B5
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_1837FB0B5
        endif
		ulong local55 = 0

		System.Single single7 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local55, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single7

		INSN_1837FB0B5:

		if ( == 0)
            goto INSN_1837FB10A
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_1837FB10A
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.Rotation_Value = single8

		System.Single single9 = netBuffer.ReadFloat()
		this. = single9

		System.Single single10 = netBuffer.ReadFloat()
		this. = single10

		System.Single single11 = netBuffer.ReadFloat()
		this. = single11

		INSN_1837FB10A:

		if ( == 0)
            goto INSN_1837FB17A
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_1837FB17A
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1837FB17A:
		return


