Type: Snapshot_achcbdhidik


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_achcbdhidik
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
                goto INSN_18374D4EC
            endif

		    netBuffer.Write()

		    INSN_18374D4EC:

		    if (item == 0)
                goto INSN_18374D538
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_18374D538:
		endif
        

		if (item == 0)
            goto INSN_18374D5BB
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18374D5BB
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_18374D5BB:

		if (item == 0)
            goto INSN_18374D634
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18374D634
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_18374D634:

		if (item == 0)
            goto INSN_18374D8B0
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18374D8B0
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local41 = 0

		if (local41 > lifeTime_Duration)
            goto INSN_18374D6A1
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_18374D843
        endif

		INSN_18374D6A1:
		System.Object[] local42 = new System.Object[4]

		if (local42 == 0)
            goto INSN_18374D6F5
        endif

		if (local42 == 0)
            goto INSN_18374D942
        endif

		INSN_18374D6F5:
		local42[0] = local42

		if (local42 == 0)
            goto INSN_18374D748
        endif

		if (local42 == 0)
            goto INSN_18374D962
        endif

		INSN_18374D748:
		local42[1] = local42

		if (local42 == 0)
            goto INSN_18374D798
        endif

		if (local42 == 0)
            goto INSN_18374D982
        endif

		INSN_18374D798:
		local42[2] = local42

		if (local42 == 0)
            goto INSN_18374D7E8
        endif

		if (local42 == 0)
            goto INSN_18374D9A2
        endif

		INSN_18374D7E8:
		local42[3] = local42

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local42) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_18374D843:
		local44 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18374D856
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_18374D859
        endif

		INSN_18374D856:

		INSN_18374D859:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18374D86D
        endif

		if (local41 <= 10000)
            goto INSN_18374D870
        endif

		INSN_18374D86D:
		ulong local51 = 0

		INSN_18374D870:
		ulong local53 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local51, local53, 10000, local54) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18374D8B0:

		if ( == 0)
            goto INSN_18374D91B
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_18374D91B
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_18374D91B:
		return
		throw new System.NullReferenceException()

		INSN_18374D942:

		INSN_18374D962:

		INSN_18374D982:

		INSN_18374D9A2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_achcbdhidik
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
                goto INSN_18374D0EC
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18374D0EC:

		    if (boolean3 == False)
                goto INSN_18374D11D
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_18374D11D:
		endif
        

		if (local3 == 0)
            goto INSN_18374D198
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_18374D198
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18374D198:

		if (local3 == 0)
            goto INSN_18374D1F1
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18374D1F1
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_18374D1F1:

		if (local3 == 0)
            goto INSN_18374D252
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_18374D252
        endif
		ulong local37 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local37, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_18374D252:

		if ( == 0)
            goto INSN_18374D2A7
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_18374D2A7
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.Rotation_Value = single2

		System.Single single3 = netBuffer.ReadFloat()
		this. = single3

		System.Single single4 = netBuffer.ReadFloat()
		this. = single4

		System.Single single5 = netBuffer.ReadFloat()
		this. = single5

		INSN_18374D2A7:
		return


