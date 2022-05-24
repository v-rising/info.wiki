Type: Snapshot_cdciecbgkc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cdciecbgkc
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

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    endif
            

		    if (item == 0)
                goto INSN_184D1D4A5
            endif
		    ProjectM.Network.NetworkId abilityOwner_AbilityGroup = this.AbilityOwner_AbilityGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityOwner_AbilityGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()
		endif
        
		ulong local28 = 0

		if (item == 0)
            goto INSN_184D1D70E
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184D1D70E
        endif
		System.Single absorbBuff_AbsorbValue = this.AbsorbBuff_AbsorbValue

		if (local28 > absorbBuff_AbsorbValue)
            goto INSN_184D1D4FF
        endif

		if (absorbBuff_AbsorbValue <= 10000)
            goto INSN_184D1D6A1
        endif

		INSN_184D1D4FF:
		System.Object[] local32 = new System.Object[4]

		if (local32 == 0)
            goto INSN_184D1D553
        endif

		if (local32 == 0)
            goto INSN_184D1DBD7
        endif

		INSN_184D1D553:
		local32[0] = local32

		if (local32 == 0)
            goto INSN_184D1D5A6
        endif

		if (local32 == 0)
            goto INSN_184D1DBF7
        endif

		INSN_184D1D5A6:
		local32[1] = local32

		if (local32 == 0)
            goto INSN_184D1D5F6
        endif

		if (local32 == 0)
            goto INSN_184D1DC17
        endif

		INSN_184D1D5F6:
		local32[2] = local32

		if (local32 == 0)
            goto INSN_184D1D646
        endif

		if (local32 == 0)
            goto INSN_184D1DC37
        endif

		INSN_184D1D646:
		local32[3] = local32

		System.String string = System.String.Format("Synced Float '(float)AbsorbBuff_AbsorbValue' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local32) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single absorbBuff_AbsorbValue2 = this.AbsorbBuff_AbsorbValue

		INSN_184D1D6A1:
		local34 = absorbBuff_AbsorbValue2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184D1D6B4
        endif

		if (absorbBuff_AbsorbValue2 <= 10000)
            goto INSN_184D1D6B7
        endif

		INSN_184D1D6B4:

		INSN_184D1D6B7:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184D1D6CB
        endif

		if (local28 <= 10000)
            goto INSN_184D1D6CE
        endif

		INSN_184D1D6CB:
		ulong local41 = 0

		INSN_184D1D6CE:
		ulong local43 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local41, local43, 10000, local44) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184D1D70E:

		if (item == 0)
            goto INSN_184D1D7F2
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string == 0)
            goto INSN_184D1D791
        endif
		System.Byte buff_Stacks = this.Buff_Stacks

		netBuffer.Write(buff_Stacks) //(Byte source)

		INSN_184D1D791:

		if (string == 0)
            goto INSN_184D1D7A6
        endif

		netBuffer.Write(local41) //(Double source)

		INSN_184D1D7A6:

		if (string == 0)
            goto INSN_184D1D7F2
        endif
		ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184D1D7F2:

		if ( == 0)
            goto INSN_184D1D864
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_184D1D864
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_184D1D864:

		if ( == 0)
            goto INSN_184D1D8D6
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184D1D8D6
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184D1D8D6:

		if ( == 0)
            goto INSN_184D1DB2C
        endif
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184D1DB2C
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local28 > lifeTime_Duration)
            goto INSN_184D1D91D
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_184D1DABF
        endif

		INSN_184D1D91D:
		System.Object[] local71 = new System.Object[4]

		if (local71 == 0)
            goto INSN_184D1D971
        endif

		if (local71 == 0)
            goto INSN_184D1DC57
        endif

		INSN_184D1D971:
		local71[0] = local71

		if (local71 == 0)
            goto INSN_184D1D9C4
        endif

		if (local71 == 0)
            goto INSN_184D1DC7D
        endif

		INSN_184D1D9C4:
		local71[1] = local71

		if (local71 == 0)
            goto INSN_184D1DA14
        endif

		if (local71 == 0)
            goto INSN_184D1DC9D
        endif

		INSN_184D1DA14:
		local71[2] = local71

		if (local71 == 0)
            goto INSN_184D1DA64
        endif

		if (local71 == 0)
            goto INSN_184D1DCBD
        endif

		INSN_184D1DA64:
		local71[3] = local71

		System.String string2 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local71) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_184D1DABF:
		local73 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_184D1DAD2
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_184D1DAD5
        endif

		INSN_184D1DAD2:

		INSN_184D1DAD5:

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_184D1DAE9
        endif

		if (local28 <= 10000)
            goto INSN_184D1DAEC
        endif

		INSN_184D1DAE9:
		ulong local80 = 0

		INSN_184D1DAEC:
		ulong local82 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local80, local82, 10000, local83) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184D1DB2C:

		if ( == 0)
            goto INSN_184D1DB9E
        endif
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string2 == 0)
            goto INSN_184D1DB9E
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184D1DB9E:
		return
		throw new System.NullReferenceException()

		INSN_184D1DBD7:

		INSN_184D1DBF7:

		INSN_184D1DC17:

		INSN_184D1DC37:

		INSN_184D1DC57:

		INSN_184D1DC7D:

		INSN_184D1DC9D:

		INSN_184D1DCBD:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cdciecbgkc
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

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.AbilityOwner_Ability = networkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    endif
            

		    if (boolean2 == False)
                goto INSN_184D1CF4C
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityOwner_AbilityGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local27 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D1CF4C:
		endif
        

		if (local3 == 0)
            goto INSN_184D1CFAC
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_184D1CFAC
        endif
		ulong local31 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local31, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.AbsorbBuff_AbsorbValue = single

		INSN_184D1CFAC:

		if (local3 == 0)
            goto INSN_184D1D03D
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_184D1CFF7
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.Buff_Stacks = byte

		INSN_184D1CFF7:

		if (boolean5 == False)
            goto INSN_184D1D00C
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184D1D00C:

		if (boolean6 == False)
            goto INSN_184D1D03D
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Buff_Target = networkId3

		INSN_184D1D03D:

		if ( == 0)
            goto INSN_184D1D0B5
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184D1D0B5
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D1D0B5:

		if ( == 0)
            goto INSN_184D1D0F6
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_184D1D0F6
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId5

		INSN_184D1D0F6:

		if ( == 0)
            goto INSN_184D1D151
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_184D1D151
        endif
		ulong local58 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local58, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single2

		INSN_184D1D151:

		if ( == 0)
            goto INSN_184D1D1C1
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_184D1D1C1
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D1D1C1:
		return


