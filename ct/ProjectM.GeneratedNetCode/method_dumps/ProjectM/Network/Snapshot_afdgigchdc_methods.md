Type: Snapshot_afdgigchdc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_afdgigchdc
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
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18505BA1C
            endif

		    netBuffer.Write()

		    INSN_18505BA1C:

		    if (item == 0)
                goto INSN_18505BA68
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_18505BA68:
		endif
        

		if (item == 0)
            goto INSN_18505BAEB
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18505BAEB
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_18505BAEB:

		if (item == 0)
            goto INSN_18505BB64
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18505BB64
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_18505BB64:

		if (item == 0)
            goto INSN_18505BDE0
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18505BDE0
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local41 = 0

		if (local41 > lifeTime_Duration)
            goto INSN_18505BBD1
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_18505BD73
        endif

		INSN_18505BBD1:
		System.Object[] local42 = new System.Object[4]

		if (local42 == 0)
            goto INSN_18505BC25
        endif

		if (local42 == 0)
            goto INSN_18505BEBE
        endif

		INSN_18505BC25:
		local42[0] = local42

		if (local42 == 0)
            goto INSN_18505BC78
        endif

		if (local42 == 0)
            goto INSN_18505BEDE
        endif

		INSN_18505BC78:
		local42[1] = local42

		if (local42 == 0)
            goto INSN_18505BCC8
        endif

		if (local42 == 0)
            goto INSN_18505BEFE
        endif

		INSN_18505BCC8:
		local42[2] = local42

		if (local42 == 0)
            goto INSN_18505BD18
        endif

		if (local42 == 0)
            goto INSN_18505BF1E
        endif

		INSN_18505BD18:
		local42[3] = local42

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local42) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_18505BD73:
		local44 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18505BD86
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_18505BD89
        endif

		INSN_18505BD86:

		INSN_18505BD89:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18505BD9D
        endif

		if (local41 <= 10000)
            goto INSN_18505BDA0
        endif

		INSN_18505BD9D:
		ulong local51 = 0

		INSN_18505BDA0:
		ulong local53 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local51, local53, 10000, local54) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18505BDE0:

		if ( == 0)
            goto INSN_18505BE97
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string == 0)
            goto INSN_18505BE62
        endif

		netBuffer.Write()
		System.Single single = this.TravelBuff_EndPosition.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.TravelBuff_EndPosition.z

		netBuffer.Write(single2) //(Single source)

		INSN_18505BE62:

		if (string == 0)
            goto INSN_18505BE97
        endif

		netBuffer.Write()
		System.Single single3 = this.TravelBuff_StartPosition.y

		netBuffer.Write(single3) //(Single source)
		System.Single single4 = this.TravelBuff_StartPosition.z

		netBuffer.Write(single4) //(Single source)

		INSN_18505BE97:
		return
		throw new System.NullReferenceException()

		INSN_18505BEBE:

		INSN_18505BEDE:

		INSN_18505BEFE:

		INSN_18505BF1E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_afdgigchdc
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
                goto INSN_18505B5D9
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18505B5D9:

		    if (boolean3 == False)
                goto INSN_18505B60A
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_18505B60A:
		endif
        

		if (local3 == 0)
            goto INSN_18505B688
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_18505B688
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18505B688:

		if (local3 == 0)
            goto INSN_18505B6D1
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18505B6D1
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_18505B6D1:

		if (local3 == 0)
            goto INSN_18505B732
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_18505B732
        endif
		ulong local37 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local37, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_18505B732:

		if ( == 0)
            goto INSN_18505B7C0
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_18505B78B
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.TravelBuff_EndPosition = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.TravelBuff_EndPosition.y = single3

		System.Single single4 = netBuffer.ReadFloat()
		this.TravelBuff_EndPosition.z = single4

		INSN_18505B78B:

		if (boolean8 == False)
            goto INSN_18505B7C0
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.TravelBuff_StartPosition = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.TravelBuff_StartPosition.y = single6

		System.Single single7 = netBuffer.ReadFloat()
		this.TravelBuff_StartPosition.z = single7

		INSN_18505B7C0:
		return


