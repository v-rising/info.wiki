Type: Snapshot_acgfefhihji


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acgfefhihji
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 25 = 25
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 9) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184F03FE8
            endif

		    netBuffer.Write()

		    INSN_184F03FE8:

		    if (item == 0)
                goto INSN_184F04034
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184F04034:
		endif
        

		if (item == 0)
            goto INSN_184F04099
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184F04099
        endif

		netBuffer.Write()
		System.Single single = this.DeathRagdollForce_Force.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.DeathRagdollForce_Force.z

		netBuffer.Write(single2) //(Single source)

		INSN_184F04099:

		if (item == 0)
            goto INSN_184F0410A
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184F0410A
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184F0410A:

		if (item == 0)
            goto INSN_184F0417B
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184F0417B
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184F0417B:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184F041B5
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_184F041B5:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184F04430
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local57 = 0

		if (local57 > lifeTime_Duration)
            goto INSN_184F04221
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_184F043C3
        endif

		INSN_184F04221:
		System.Object[] local58 = new System.Object[4]

		if (local58 == 0)
            goto INSN_184F04275
        endif

		if (local58 == 0)
            goto INSN_184F046AD
        endif

		INSN_184F04275:
		local58[0] = local58

		if (local58 == 0)
            goto INSN_184F042C8
        endif

		if (local58 == 0)
            goto INSN_184F046CD
        endif

		INSN_184F042C8:
		local58[1] = local58

		if (local58 == 0)
            goto INSN_184F04318
        endif

		if (local58 == 0)
            goto INSN_184F046ED
        endif

		INSN_184F04318:
		local58[2] = local58

		if (local58 == 0)
            goto INSN_184F04368
        endif

		if (local58 == 0)
            goto INSN_184F0470D
        endif

		INSN_184F04368:
		local58[3] = local58

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local58) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_184F043C3:
		local60 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184F043D6
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_184F043D9
        endif

		INSN_184F043D6:

		INSN_184F043D9:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184F043ED
        endif

		if (local57 <= 10000)
            goto INSN_184F043F0
        endif

		INSN_184F043ED:
		ulong local67 = 0

		INSN_184F043F0:
		ulong local69 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local67, local69, 10000, local70) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F04430:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

		[instruction error - managed method being called is null]
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string == 0)
            goto INSN_184F044FA
        endif
		System.Single mountBuff_FeedProgressTime = this.MountBuff_FeedProgressTime

		netBuffer.Write(mountBuff_FeedProgressTime) //(Single source)

		INSN_184F044FA:

		if (string == 0)
            goto INSN_184F0450F
        endif
		System.Single mountBuff_FeedTime = this.MountBuff_FeedTime

		netBuffer.Write(mountBuff_FeedTime) //(Single source)

		INSN_184F0450F:

		if (string == 0)
            goto INSN_184F04524
        endif
		System.Single mountBuff_Health = this.MountBuff_Health

		netBuffer.Write(mountBuff_Health) //(Single source)

		INSN_184F04524:
		System.Boolean mountBuff_IsFed = this.MountBuff_IsFed

		netBuffer.Write(mountBuff_IsFed) //(Boolean value)
		System.Single mountBuff_MaxHealth = this.MountBuff_MaxHealth

		netBuffer.Write(mountBuff_MaxHealth) //(Single source)

		if (string == 0)
            goto INSN_184F0457D
        endif
		  = this.

		netBuffer.WriteFixedString64()

		INSN_184F0457D:
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_184F045F5
        endif
		ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184F045F5:
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_184F0466D
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_184F0466D:
		return
		throw new System.NullReferenceException()

		INSN_184F046AD:

		INSN_184F046CD:

		INSN_184F046ED:

		INSN_184F0470D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acgfefhihji
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 9 = 9
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 9) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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
		System.Int32 8 = 8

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
                goto INSN_184F039CF
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184F039CF:

		    if (boolean3 == False)
                goto INSN_184F03A00
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_184F03A00:
		endif
        

		if (local3 == 0)
            goto INSN_184F03A4C
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_184F03A4C
        endif

		System.Single single = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single

		System.Single single2 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single3

		INSN_184F03A4C:

		if (local3 == 0)
            goto INSN_184F03ABA
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184F03ABA
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F03ABA:

		if (local3 == 0)
            goto INSN_184F03AF9
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184F03AF9
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_184F03AF9:

		if ( == 0)
            goto INSN_184F03B1C
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184F03B1C
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_184F03B1C:

		if ( == 0)
            goto INSN_184F03B77
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_184F03B77
        endif
		ulong local53 = 0

		System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local53, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single4

		INSN_184F03B77:

		if ( == 0)
            goto INSN_184F03C5F
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		System.Boolean boolean12 = netBuffer.ReadBoolean()

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_184F03BDA
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.MountBuff_FeedProgressTime = single5

		INSN_184F03BDA:

		if (boolean10 == False)
            goto INSN_184F03BEF
        endif

		System.Single single6 = netBuffer.ReadFloat()
		this.MountBuff_FeedTime = single6

		INSN_184F03BEF:

		if (boolean11 == False)
            goto INSN_184F03C04
        endif

		System.Single single7 = netBuffer.ReadFloat()
		this.MountBuff_Health = single7

		INSN_184F03C04:

		System.Boolean boolean14 = netBuffer.ReadBoolean()
		this.MountBuff_IsFed = boolean14

		if (boolean12 == False)
            goto INSN_184F03C27
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.MountBuff_MaxHealth = single8

		INSN_184F03C27:

		if (boolean13 == False)
            goto INSN_184F03C5F
        endif

		Unity.Collections.FixedString64 fixedString64 = .ReadFixedString64()
		this.MountBuff_Name = constant76
		  = fixedString64.
		this. = local53
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		this.MountBuff_Name.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.MountBuff_Name.bytes.offset0032.byte0014 = byte00142

		INSN_184F03C5F:

		if ( == 0)
            goto INSN_184F03CBB
        endif

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		if (boolean15 == False)
            goto INSN_184F03CBB
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpellTarget_Target = networkId4

		INSN_184F03CBB:

		if ( == 0)
            goto INSN_184F03D2E
        endif

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		if (boolean16 == False)
            goto INSN_184F03D2E
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F03D2E:
		return


