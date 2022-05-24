Type: Snapshot_aghhkgkfc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aghhkgkfc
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
                goto INSN_18392B396
            endif

		    netBuffer.Write()

		    INSN_18392B396:

		    if (item == 0)
                goto INSN_18392B3E2
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()
		endif
        
		ulong local28 = 0

		if (item == 0)
            goto INSN_18392B75E
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (item == 0)
            goto INSN_18392B6C4
        endif
		System.Single dash_Range = this.Dash_Range

		if (local28 > dash_Range)
            goto INSN_18392B4AE
        endif

		if (dash_Range <= 300)
            goto INSN_18392B655
        endif

		INSN_18392B4AE:
		System.Object[] local38 = new System.Object[4]

		if (local38 == 0)
            goto INSN_18392B502
        endif

		if (local38 == 0)
            goto INSN_18392BB4F
        endif

		INSN_18392B502:
		local38[0] = local38

		if (local38 == 0)
            goto INSN_18392B555
        endif

		if (local38 == 0)
            goto INSN_18392BB6F
        endif

		INSN_18392B555:
		local38[1] = local38

		if (local38 == 0)
            goto INSN_18392B5A5
        endif

		if (local38 == 0)
            goto INSN_18392BB8F
        endif

		INSN_18392B5A5:
		local38[2] = local38

		if (local38 == 0)
            goto INSN_18392B5F5
        endif

		if (local38 == 0)
            goto INSN_18392BBAF
        endif

		INSN_18392B5F5:
		local38[3] = local38

		System.String string = System.String.Format("Synced Float '(float)Dash_Range' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local38) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single dash_Range2 = this.Dash_Range

		INSN_18392B655:
		local40 = dash_Range2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18392B669
        endif

		if (dash_Range2 <= 300)
            goto INSN_18392B66D
        endif

		INSN_18392B669:

		INSN_18392B66D:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18392B680
        endif

		if (local28 <= 300)
            goto INSN_18392B683
        endif

		INSN_18392B680:
		ulong local47 = 0

		INSN_18392B683:
		ulong local49 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local47, local49, 300, local50) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18392B6C4:

		if (item == 0)
            goto INSN_18392B6E4
        endif
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_18392B6E4:

		if (item == 0)
            goto INSN_18392B719
        endif

		netBuffer.Write()
		System.Single single = this.Dash_StartPosition.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Dash_StartPosition.z

		netBuffer.Write(single2) //(Single source)

		INSN_18392B719:

		if (local38 == 0)
            goto INSN_18392B75E
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_18392B75E:

		if ( == 0)
            goto INSN_18392B7D0
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_18392B7D0
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_18392B7D0:

		if ( == 0)
            goto INSN_18392B842
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18392B842
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_18392B842:

		if ( == 0)
            goto INSN_18392BAA3
        endif
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18392BAA3
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local28 > lifeTime_Duration)
            goto INSN_18392B892
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_18392BA34
        endif

		INSN_18392B892:
		System.Object[] local80 = new System.Object[4]

		if (local80 == 0)
            goto INSN_18392B8E6
        endif

		if (local80 == 0)
            goto INSN_18392BBCF
        endif

		INSN_18392B8E6:
		local80[0] = local80

		if (local80 == 0)
            goto INSN_18392B939
        endif

		if (local80 == 0)
            goto INSN_18392BBF5
        endif

		INSN_18392B939:
		local80[1] = local80

		if (local80 == 0)
            goto INSN_18392B989
        endif

		if (local80 == 0)
            goto INSN_18392BC15
        endif

		INSN_18392B989:
		local80[2] = local80

		if (local80 == 0)
            goto INSN_18392B9D9
        endif

		if (local80 == 0)
            goto INSN_18392BC35
        endif

		INSN_18392B9D9:
		local80[3] = local80

		System.String string2 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local80) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_18392BA34:
		local82 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_18392BA48
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_18392BA4C
        endif

		INSN_18392BA48:

		INSN_18392BA4C:

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_18392BA5F
        endif

		if (local28 <= 10000)
            goto INSN_18392BA62
        endif

		INSN_18392BA5F:
		ulong local89 = 0

		INSN_18392BA62:
		ulong local91 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local89, local91, 10000, local92) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18392BAA3:

		if ( == 0)
            goto INSN_18392BB15
        endif
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string2 == 0)
            goto INSN_18392BB15
        endif
		ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_18392BB15:
		return
		throw new System.NullReferenceException()

		INSN_18392BB4F:

		INSN_18392BB6F:

		INSN_18392BB8F:

		INSN_18392BBAF:

		INSN_18392BBCF:

		INSN_18392BBF5:

		INSN_18392BC15:

		INSN_18392BC35:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aghhkgkfc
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
                goto INSN_18392AE5E
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18392AE5E:

		    if (boolean3 == False)
                goto INSN_18392AE8F
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId
		endif
        

		if (local3 == 0)
            goto INSN_18392AFAB
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_18392AF17
        endif
		ulong local33 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local33, 300, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Dash_Range = single

		INSN_18392AF17:

		if (boolean5 == False)
            goto INSN_18392AF31
        endif
		ulong local37 = 0
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.ReadRangedInteger(local37, 2) //(Int32 min, Int32 max)
		this.Dash_RotationMode = int32

		INSN_18392AF31:

		if (boolean6 == False)
            goto INSN_18392AF66
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.Dash_StartPosition = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.Dash_StartPosition.y = single3

		System.Single single4 = netBuffer.ReadFloat()
		this.Dash_StartPosition.z = single4

		INSN_18392AF66:

		if (boolean7 == False)
            goto INSN_18392AFAB
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.Dash_StartRotation = single5

		System.Single single6 = netBuffer.ReadFloat()
		this. = single6

		System.Single single7 = netBuffer.ReadFloat()
		this. = single7

		System.Single single8 = netBuffer.ReadFloat()
		this. = single8

		INSN_18392AFAB:

		if (local3 == 0)
            goto INSN_18392B02B
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_18392B02B
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18392B02B:

		if ( == 0)
            goto INSN_18392B084
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_18392B084
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_18392B084:

		if ( == 0)
            goto INSN_18392B0DF
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_18392B0DF
        endif
		ulong local66 = 0

		System.Single single9 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local66, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single9

		INSN_18392B0DF:

		if ( == 0)
            goto INSN_18392B120
        endif

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		if (boolean11 == False)
            goto INSN_18392B120
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpellTarget_Target = networkId4

		INSN_18392B120:
		return


