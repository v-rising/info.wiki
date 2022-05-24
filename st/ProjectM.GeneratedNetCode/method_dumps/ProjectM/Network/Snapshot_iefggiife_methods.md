Type: Snapshot_iefggiife


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_iefggiife
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		System.Int32 11 = 11
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		ulong local16 = 0

		if (item != 0)
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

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
                    goto INSN_1820BB83D
                endif

		        if (local25 == 0)
                    goto INSN_1820BBE1E
                endif

		        INSN_1820BB83D:
		        local25[0] = local25

		        if (local25 == 0)
                    goto INSN_1820BB88F
                endif

		        if (local25 == 0)
                    goto INSN_1820BBE3E
                endif

		        INSN_1820BB88F:
		        local25[1] = local25

		        if (local25 == 0)
                    goto INSN_1820BB8DF
                endif

		        if (local25 == 0)
                    goto INSN_1820BBE5E
                endif

		        INSN_1820BB8DF:
		        local25[2] = local25

		        if (local25 == 0)
                    goto INSN_1820BB92F
                endif

		        if (local25 == 0)
                    goto INSN_1820BBE7E
                endif

		        INSN_1820BB92F:
		        local25[3] = local25

		        System.String string = System.String.Format("Synced Float '(float)Dash_Range' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local25) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1820BB9A1
                endif

		        INSN_1820BB9A1:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1820BB9B8
                endif

		        if (local16 <= 300)
                    goto INSN_1820BB9BB
                endif

		        INSN_1820BB9B8:
		        ulong local32 = 0

		        INSN_1820BB9BB:
		        ulong local34 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local34, 300, local35) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_1820BBA1B
            endif
		    System.Int32 2 = 2

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_1820BBA1B:

		    if (item == 0)
                goto INSN_1820BBA50
            endif

		    netBuffer.Write()
		    System.Single single = this.Dash_StartPosition.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Dash_StartPosition.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_1820BBA50:

		    if (item == 0)
                goto INSN_1820BBA95
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_1820BBA95:
		endif
        
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_1820BBB11
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_1820BBB11:

		if (item == 0)
            goto INSN_1820BBB82
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1820BBB82
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1820BBB82:

		if (item == 0)
            goto INSN_1820BBDDF
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1820BBDDF
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local16 > lifeTime_Duration)
            goto INSN_1820BBBD0
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_1820BBD72
        endif

		INSN_1820BBBD0:
		System.Object[] local65 = new System.Object[4]

		if (local65 == 0)
            goto INSN_1820BBC24
        endif

		if (local65 == 0)
            goto INSN_1820BBE9E
        endif

		INSN_1820BBC24:
		local65[0] = local65

		if (local65 == 0)
            goto INSN_1820BBC77
        endif

		if (local65 == 0)
            goto INSN_1820BBEC4
        endif

		INSN_1820BBC77:
		local65[1] = local65

		if (local65 == 0)
            goto INSN_1820BBCC7
        endif

		if (local65 == 0)
            goto INSN_1820BBEE4
        endif

		INSN_1820BBCC7:
		local65[2] = local65

		if (local65 == 0)
            goto INSN_1820BBD17
        endif

		if (local65 == 0)
            goto INSN_1820BBF04
        endif

		INSN_1820BBD17:
		local65[3] = local65

		System.String string2 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local65) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_1820BBD72:
		local67 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_1820BBD85
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_1820BBD88
        endif

		INSN_1820BBD85:

		INSN_1820BBD88:

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_1820BBD9C
        endif

		if (local16 <= 10000)
            goto INSN_1820BBD9F
        endif

		INSN_1820BBD9C:
		ulong local74 = 0

		INSN_1820BBD9F:
		ulong local76 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local74, local76, 10000, local77) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1820BBDDF:
		return
		throw new System.NullReferenceException()

		INSN_1820BBE1E:

		INSN_1820BBE3E:

		INSN_1820BBE5E:

		INSN_1820BBE7E:

		INSN_1820BBE9E:

		INSN_1820BBEC4:

		INSN_1820BBEE4:

		INSN_1820BBF04:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_iefggiife
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 4) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local19 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local19, 300, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.Dash_Range = single
		    endif
            

		    if (boolean2 == False)
                goto INSN_1820BB3B6
            endif
		    ulong local23 = 0
		    System.Int32 2 = 2

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local23, 2) //(Int32 min, Int32 max)
		    this.Dash_RotationMode = int32

		    INSN_1820BB3B6:

		    if (boolean3 == False)
                goto INSN_1820BB3E8
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Dash_StartPosition = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.Dash_StartPosition.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.Dash_StartPosition.z = single4

		    INSN_1820BB3E8:

		    if (boolean4 == False)
                goto INSN_1820BB429
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.Dash_StartRotation = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this. = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this. = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this. = single8

		    INSN_1820BB429:
		endif
        

		if (local3 == 0)
            goto INSN_1820BB4AE
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1820BB4AE
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1820BB4AE:

		if (local3 == 0)
            goto INSN_1820BB507
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1820BB507
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId2

		INSN_1820BB507:

		if (local3 == 0)
            goto INSN_1820BB564
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_1820BB564
        endif
		ulong local52 = 0

		System.Single single9 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local52, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single9

		INSN_1820BB564:
		return


