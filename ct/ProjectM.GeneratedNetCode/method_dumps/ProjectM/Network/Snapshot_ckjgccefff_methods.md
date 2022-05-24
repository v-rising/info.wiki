Type: Snapshot_ckjgccefff


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ckjgccefff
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
		ulong local16 = 0

		if (item != 0)
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        if (local16 <= constant35)
		        endif
                
		        System.Object[] local25 = new System.Object[4]

		        if (local25 == 0)
                    goto INSN_184F2C198
                endif

		        if (local25 == 0)
                    goto INSN_184F2C7EC
                endif

		        INSN_184F2C198:
		        local25[0] = local25

		        if (local25 == 0)
                    goto INSN_184F2C1EA
                endif

		        if (local25 == 0)
                    goto INSN_184F2C80C
                endif

		        INSN_184F2C1EA:
		        local25[1] = local25

		        if (local25 == 0)
                    goto INSN_184F2C23A
                endif

		        if (local25 == 0)
                    goto INSN_184F2C82C
                endif

		        INSN_184F2C23A:
		        local25[2] = local25

		        if (local25 == 0)
                    goto INSN_184F2C28A
                endif

		        if (local25 == 0)
                    goto INSN_184F2C84C
                endif

		        INSN_184F2C28A:
		        local25[3] = local25

		        System.String string = System.String.Format("Synced Float '(float)Dash_Range' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local25) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184F2C2FC
                endif

		        INSN_184F2C2FC:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184F2C313
                endif

		        if (local16 <= 300)
                    goto INSN_184F2C316
                endif

		        INSN_184F2C313:
		        ulong local32 = 0

		        INSN_184F2C316:
		        ulong local34 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local34, 300, local35) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_184F2C376
            endif
		    System.Int32 2 = 2

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_184F2C376:

		    if (item == 0)
                goto INSN_184F2C3AB
            endif

		    netBuffer.Write()
		    System.Single single = this.Dash_StartPosition.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Dash_StartPosition.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184F2C3AB:

		    if (item == 0)
                goto INSN_184F2C3F0
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_184F2C3F0:
		endif
        
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184F2C471
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184F2C471:

		if (item == 0)
            goto INSN_184F2C4E2
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184F2C4E2
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184F2C4E2:

		if (item == 0)
            goto INSN_184F2C73F
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184F2C73F
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local16 > lifeTime_Duration)
            goto INSN_184F2C530
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_184F2C6D2
        endif

		INSN_184F2C530:
		System.Object[] local65 = new System.Object[4]

		if (local65 == 0)
            goto INSN_184F2C584
        endif

		if (local65 == 0)
            goto INSN_184F2C86C
        endif

		INSN_184F2C584:
		local65[0] = local65

		if (local65 == 0)
            goto INSN_184F2C5D7
        endif

		if (local65 == 0)
            goto INSN_184F2C892
        endif

		INSN_184F2C5D7:
		local65[1] = local65

		if (local65 == 0)
            goto INSN_184F2C627
        endif

		if (local65 == 0)
            goto INSN_184F2C8B2
        endif

		INSN_184F2C627:
		local65[2] = local65

		if (local65 == 0)
            goto INSN_184F2C677
        endif

		if (local65 == 0)
            goto INSN_184F2C8D2
        endif

		INSN_184F2C677:
		local65[3] = local65

		System.String string2 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local65) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_184F2C6D2:
		local67 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_184F2C6E5
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_184F2C6E8
        endif

		INSN_184F2C6E5:

		INSN_184F2C6E8:

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_184F2C6FC
        endif

		if (local16 <= 10000)
            goto INSN_184F2C6FF
        endif

		INSN_184F2C6FC:
		ulong local74 = 0

		INSN_184F2C6FF:
		ulong local76 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local74, local76, 10000, local77) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F2C73F:

		if (item == 0)
            goto INSN_184F2C7B0
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string2 == 0)
            goto INSN_184F2C7B0
        endif
		ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184F2C7B0:
		return
		throw new System.NullReferenceException()

		INSN_184F2C7EC:

		INSN_184F2C80C:

		INSN_184F2C82C:

		INSN_184F2C84C:

		INSN_184F2C86C:

		INSN_184F2C892:

		INSN_184F2C8B2:

		INSN_184F2C8D2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ckjgccefff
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

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local20 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local20, 300, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.Dash_Range = single
		    endif
            

		    if (boolean2 == False)
                goto INSN_184F2BCAB
            endif
		    ulong local24 = 0
		    System.Int32 2 = 2

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local24, 2) //(Int32 min, Int32 max)
		    this.Dash_RotationMode = int32

		    INSN_184F2BCAB:

		    if (boolean3 == False)
                goto INSN_184F2BCDD
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Dash_StartPosition = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.Dash_StartPosition.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.Dash_StartPosition.z = single4

		    INSN_184F2BCDD:

		    if (boolean4 == False)
                goto INSN_184F2BD1E
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.Dash_StartRotation = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this. = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this. = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this. = single8

		    INSN_184F2BD1E:
		endif
        

		if (local3 == 0)
            goto INSN_184F2BDA0
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184F2BDA0
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F2BDA0:

		if (local3 == 0)
            goto INSN_184F2BDF9
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184F2BDF9
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId2

		INSN_184F2BDF9:

		if (local3 == 0)
            goto INSN_184F2BE59
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184F2BE59
        endif
		ulong local53 = 0

		System.Single single9 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local53, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single9

		INSN_184F2BE59:

		if ( == 0)
            goto INSN_184F2BE9A
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_184F2BE9A
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpellTarget_Target = networkId3

		INSN_184F2BE9A:
		return


