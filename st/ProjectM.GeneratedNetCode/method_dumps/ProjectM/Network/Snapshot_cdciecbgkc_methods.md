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
                goto INSN_1835C7425
            endif
		    ProjectM.Network.NetworkId abilityOwner_AbilityGroup = this.AbilityOwner_AbilityGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityOwner_AbilityGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()
		endif
        
		ulong local28 = 0

		if (item == 0)
            goto INSN_1835C768E
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_1835C768E
        endif
		System.Single absorbBuff_AbsorbValue = this.AbsorbBuff_AbsorbValue

		if (local28 > absorbBuff_AbsorbValue)
            goto INSN_1835C747F
        endif

		if (absorbBuff_AbsorbValue <= 10000)
            goto INSN_1835C7621
        endif

		INSN_1835C747F:
		System.Object[] local32 = new System.Object[4]

		if (local32 == 0)
            goto INSN_1835C74D3
        endif

		if (local32 == 0)
            goto INSN_1835C7B57
        endif

		INSN_1835C74D3:
		local32[0] = local32

		if (local32 == 0)
            goto INSN_1835C7526
        endif

		if (local32 == 0)
            goto INSN_1835C7B77
        endif

		INSN_1835C7526:
		local32[1] = local32

		if (local32 == 0)
            goto INSN_1835C7576
        endif

		if (local32 == 0)
            goto INSN_1835C7B97
        endif

		INSN_1835C7576:
		local32[2] = local32

		if (local32 == 0)
            goto INSN_1835C75C6
        endif

		if (local32 == 0)
            goto INSN_1835C7BB7
        endif

		INSN_1835C75C6:
		local32[3] = local32

		System.String string = System.String.Format("Synced Float '(float)AbsorbBuff_AbsorbValue' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local32) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single absorbBuff_AbsorbValue2 = this.AbsorbBuff_AbsorbValue

		INSN_1835C7621:
		local34 = absorbBuff_AbsorbValue2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1835C7634
        endif

		if (absorbBuff_AbsorbValue2 <= 10000)
            goto INSN_1835C7637
        endif

		INSN_1835C7634:

		INSN_1835C7637:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1835C764B
        endif

		if (local28 <= 10000)
            goto INSN_1835C764E
        endif

		INSN_1835C764B:
		ulong local41 = 0

		INSN_1835C764E:
		ulong local43 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local41, local43, 10000, local44) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835C768E:

		if (item == 0)
            goto INSN_1835C7772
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
            goto INSN_1835C7711
        endif
		System.Byte buff_Stacks = this.Buff_Stacks

		netBuffer.Write(buff_Stacks) //(Byte source)

		INSN_1835C7711:

		if (string == 0)
            goto INSN_1835C7726
        endif

		netBuffer.Write(local41) //(Double source)

		INSN_1835C7726:

		if (string == 0)
            goto INSN_1835C7772
        endif
		ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1835C7772:

		if ( == 0)
            goto INSN_1835C77E4
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_1835C77E4
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_1835C77E4:

		if ( == 0)
            goto INSN_1835C7856
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_1835C7856
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1835C7856:

		if ( == 0)
            goto INSN_1835C7AAC
        endif
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_1835C7AAC
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local28 > lifeTime_Duration)
            goto INSN_1835C789D
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_1835C7A3F
        endif

		INSN_1835C789D:
		System.Object[] local71 = new System.Object[4]

		if (local71 == 0)
            goto INSN_1835C78F1
        endif

		if (local71 == 0)
            goto INSN_1835C7BD7
        endif

		INSN_1835C78F1:
		local71[0] = local71

		if (local71 == 0)
            goto INSN_1835C7944
        endif

		if (local71 == 0)
            goto INSN_1835C7BFD
        endif

		INSN_1835C7944:
		local71[1] = local71

		if (local71 == 0)
            goto INSN_1835C7994
        endif

		if (local71 == 0)
            goto INSN_1835C7C1D
        endif

		INSN_1835C7994:
		local71[2] = local71

		if (local71 == 0)
            goto INSN_1835C79E4
        endif

		if (local71 == 0)
            goto INSN_1835C7C3D
        endif

		INSN_1835C79E4:
		local71[3] = local71

		System.String string2 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local71) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_1835C7A3F:
		local73 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_1835C7A52
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_1835C7A55
        endif

		INSN_1835C7A52:

		INSN_1835C7A55:

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_1835C7A69
        endif

		if (local28 <= 10000)
            goto INSN_1835C7A6C
        endif

		INSN_1835C7A69:
		ulong local80 = 0

		INSN_1835C7A6C:
		ulong local82 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local80, local82, 10000, local83) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835C7AAC:

		if ( == 0)
            goto INSN_1835C7B1E
        endif
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string2 == 0)
            goto INSN_1835C7B1E
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1835C7B1E:
		return
		throw new System.NullReferenceException()

		INSN_1835C7B57:

		INSN_1835C7B77:

		INSN_1835C7B97:

		INSN_1835C7BB7:

		INSN_1835C7BD7:

		INSN_1835C7BFD:

		INSN_1835C7C1D:

		INSN_1835C7C3D:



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
                goto INSN_1835C6ECC
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityOwner_AbilityGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local27 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835C6ECC:
		endif
        

		if (local3 == 0)
            goto INSN_1835C6F2C
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_1835C6F2C
        endif
		ulong local31 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local31, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.AbsorbBuff_AbsorbValue = single

		INSN_1835C6F2C:

		if (local3 == 0)
            goto INSN_1835C6FBD
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_1835C6F77
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.Buff_Stacks = byte

		INSN_1835C6F77:

		if (boolean5 == False)
            goto INSN_1835C6F8C
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1835C6F8C:

		if (boolean6 == False)
            goto INSN_1835C6FBD
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Buff_Target = networkId3

		INSN_1835C6FBD:

		if ( == 0)
            goto INSN_1835C7035
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_1835C7035
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835C7035:

		if ( == 0)
            goto INSN_1835C7076
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_1835C7076
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId5

		INSN_1835C7076:

		if ( == 0)
            goto INSN_1835C70D1
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_1835C70D1
        endif
		ulong local58 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local58, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single2

		INSN_1835C70D1:

		if ( == 0)
            goto INSN_1835C7141
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_1835C7141
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835C7141:
		return


