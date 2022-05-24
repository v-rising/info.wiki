Type: Snapshot_ccgjgbjcgi


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ccgjgbjcgi
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 23 = 23
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 8) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184D1C645
            endif

		    netBuffer.Write()

		    INSN_184D1C645:

		    if (item == 0)
                goto INSN_184D1C691
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184D1C691:
		endif
        

		if (item == 0)
            goto INSN_184D1C70D
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184D1C70D
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184D1C70D:

		if (item == 0)
            goto INSN_184D1C77E
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184D1C77E
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184D1C77E:

		if (item == 0)
            goto INSN_184D1C7B7
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184D1C7B7
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_184D1C7B7:
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184D1CA32
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local48 = 0

		if (local48 > lifeTime_Duration)
            goto INSN_184D1C823
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_184D1C9C5
        endif

		INSN_184D1C823:
		System.Object[] local49 = new System.Object[4]

		if (local49 == 0)
            goto INSN_184D1C877
        endif

		if (local49 == 0)
            goto INSN_184D1CCA3
        endif

		INSN_184D1C877:
		local49[0] = local49

		if (local49 == 0)
            goto INSN_184D1C8CA
        endif

		if (local49 == 0)
            goto INSN_184D1CCC3
        endif

		INSN_184D1C8CA:
		local49[1] = local49

		if (local49 == 0)
            goto INSN_184D1C91A
        endif

		if (local49 == 0)
            goto INSN_184D1CCE3
        endif

		INSN_184D1C91A:
		local49[2] = local49

		if (local49 == 0)
            goto INSN_184D1C96A
        endif

		if (local49 == 0)
            goto INSN_184D1CD03
        endif

		INSN_184D1C96A:
		local49[3] = local49

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local49) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_184D1C9C5:
		local51 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184D1C9D8
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_184D1C9DB
        endif

		INSN_184D1C9D8:

		INSN_184D1C9DB:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184D1C9EF
        endif

		if (local48 <= 10000)
            goto INSN_184D1C9F2
        endif

		INSN_184D1C9EF:
		ulong local58 = 0

		INSN_184D1C9F2:
		ulong local60 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local58, local60, 10000, local61) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184D1CA32:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string == 0)
            goto INSN_184D1CAFC
        endif
		System.Single mountBuff_FeedProgressTime = this.MountBuff_FeedProgressTime

		netBuffer.Write(mountBuff_FeedProgressTime) //(Single source)

		INSN_184D1CAFC:

		if (string == 0)
            goto INSN_184D1CB11
        endif
		System.Single mountBuff_FeedTime = this.MountBuff_FeedTime

		netBuffer.Write(mountBuff_FeedTime) //(Single source)

		INSN_184D1CB11:

		if (string == 0)
            goto INSN_184D1CB26
        endif
		System.Single mountBuff_Health = this.MountBuff_Health

		netBuffer.Write(mountBuff_Health) //(Single source)

		INSN_184D1CB26:
		System.Boolean mountBuff_IsFed = this.MountBuff_IsFed

		netBuffer.Write(mountBuff_IsFed) //(Boolean value)
		System.Single mountBuff_MaxHealth = this.MountBuff_MaxHealth

		netBuffer.Write(mountBuff_MaxHealth) //(Single source)

		if (string == 0)
            goto INSN_184D1CB7F
        endif
		  = this.

		netBuffer.WriteFixedString64()

		INSN_184D1CB7F:
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_184D1CBF1
        endif
		ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184D1CBF1:
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_184D1CC63
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_184D1CC63:
		return
		throw new System.NullReferenceException()

		INSN_184D1CCA3:

		INSN_184D1CCC3:

		INSN_184D1CCE3:

		INSN_184D1CD03:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ccgjgbjcgi
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)

		if (constant1 == 0)
		endif
        
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 8 = 8
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 8) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		if (local3 == 0)
            goto INSN_184D1C0C4
        endif

		System.Boolean boolean = netBuffer.ReadBoolean()

		System.Boolean boolean2 = netBuffer.ReadBoolean()

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		if (boolean == False)
            goto INSN_184D1C075
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.Buff_Stacks = byte

		INSN_184D1C075:

		if (boolean2 == False)
            goto INSN_184D1C08A
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184D1C08A:

		if (boolean3 == False)
            goto INSN_184D1C0BB
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Buff_Target = networkId

		INSN_184D1C0BB:

		INSN_184D1C0C4:

		if (local3 == 0)
            goto INSN_184D1C132
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_184D1C132
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D1C132:

		if (local3 == 0)
            goto INSN_184D1C171
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184D1C171
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_184D1C171:

		if (local3 == 0)
            goto INSN_184D1C192
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184D1C192
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_184D1C192:

		if ( == 0)
            goto INSN_184D1C1ED
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184D1C1ED
        endif
		ulong local44 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local44, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_184D1C1ED:

		if ( == 0)
            goto INSN_184D1C2D5
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		System.Boolean boolean12 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_184D1C250
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.MountBuff_FeedProgressTime = single2

		INSN_184D1C250:

		if (boolean9 == False)
            goto INSN_184D1C265
        endif

		System.Single single3 = netBuffer.ReadFloat()
		this.MountBuff_FeedTime = single3

		INSN_184D1C265:

		if (boolean10 == False)
            goto INSN_184D1C27A
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.MountBuff_Health = single4

		INSN_184D1C27A:

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.MountBuff_IsFed = boolean13

		if (boolean11 == False)
            goto INSN_184D1C29D
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.MountBuff_MaxHealth = single5

		INSN_184D1C29D:

		if (boolean12 == False)
            goto INSN_184D1C2D5
        endif

		Unity.Collections.FixedString64 fixedString64 = .ReadFixedString64()
		this.MountBuff_Name = constant72
		  = fixedString64.
		this. = local44
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		this.MountBuff_Name.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.MountBuff_Name.bytes.offset0032.byte0014 = byte00142

		INSN_184D1C2D5:

		if ( == 0)
            goto INSN_184D1C32E
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		if (boolean14 == False)
            goto INSN_184D1C32E
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpellTarget_Target = networkId4

		INSN_184D1C32E:

		if ( == 0)
            goto INSN_184D1C39E
        endif

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		if (boolean15 == False)
            goto INSN_184D1C39E
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D1C39E:
		return


