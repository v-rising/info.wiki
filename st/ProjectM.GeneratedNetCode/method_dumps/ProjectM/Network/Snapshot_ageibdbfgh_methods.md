Type: Snapshot_ageibdbfgh


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ageibdbfgh
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 18 = 18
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
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)
		        System.Single _Value = this.Health_MaxHealth._Value

		        netBuffer.Write(_Value) //(Single source)
		    endif
            
		    ulong local29 = 0

		    if (item == 0)
                goto INSN_18392A270
            endif
		    System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		    if (local29 > health_MaxRecoveryHealth)
                goto INSN_18392A061
            endif

		    if (health_MaxRecoveryHealth <= 100000)
                goto INSN_18392A203
            endif

		    INSN_18392A061:
		    System.Object[] local31 = new System.Object[4]

		    if (local31 == 0)
                goto INSN_18392A0B5
            endif

		    if (local31 == 0)
                goto INSN_18392A6D6
            endif

		    INSN_18392A0B5:
		    local31[0] = local31

		    if (local31 == 0)
                goto INSN_18392A108
            endif

		    if (local31 == 0)
                goto INSN_18392A6F6
            endif

		    INSN_18392A108:
		    local31[1] = local31

		    if (local31 == 0)
                goto INSN_18392A158
            endif

		    if (local31 == 0)
                goto INSN_18392A716
            endif

		    INSN_18392A158:
		    local31[2] = local31

		    if (local31 == 0)
                goto INSN_18392A1A8
            endif

		    if (local31 == 0)
                goto INSN_18392A736
            endif

		    INSN_18392A1A8:
		    local31[3] = local31

		    System.String string = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local31) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		    INSN_18392A203:
		    local33 = health_MaxRecoveryHealth2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18392A216
            endif

		    if (health_MaxRecoveryHealth2 <= 100000)
                goto INSN_18392A219
            endif

		    INSN_18392A216:

		    INSN_18392A219:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18392A22D
            endif

		    if (local29 <= 100000)
                goto INSN_18392A230
            endif

		    INSN_18392A22D:
		    ulong local40 = 0

		    INSN_18392A230:
		    ulong local42 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local40, local42, 100000, local43) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18392A270:

		    if (item == 0)
                goto INSN_18392A285
            endif

		    netBuffer.Write(local40) //(Double source)

		    INSN_18392A285:

		    if (item == 0)
                goto INSN_18392A4B1
            endif
		    System.Single health_Value = this.Health_Value

		    if (local29 > health_Value)
                goto INSN_18392A2A2
            endif

		    if (health_Value <= 100000)
                goto INSN_18392A444
            endif

		    INSN_18392A2A2:
		    System.Object[] local46 = new System.Object[4]

		    if (local46 == 0)
                goto INSN_18392A2F6
            endif

		    if (local46 == 0)
                goto INSN_18392A756
            endif

		    INSN_18392A2F6:
		    local46[0] = local46

		    if (local46 == 0)
                goto INSN_18392A349
            endif

		    if (local46 == 0)
                goto INSN_18392A77C
            endif

		    INSN_18392A349:
		    local46[1] = local46

		    if (local46 == 0)
                goto INSN_18392A399
            endif

		    if (local46 == 0)
                goto INSN_18392A79C
            endif

		    INSN_18392A399:
		    local46[2] = local46

		    if (local46 == 0)
                goto INSN_18392A3E9
            endif

		    if (local46 == 0)
                goto INSN_18392A7BC
            endif

		    INSN_18392A3E9:
		    local46[3] = local46

		    System.String string2 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local46) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single health_Value2 = this.Health_Value

		    INSN_18392A444:
		    local48 = health_Value2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18392A457
            endif

		    if (health_Value2 <= 100000)
                goto INSN_18392A45A
            endif

		    INSN_18392A457:

		    INSN_18392A45A:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18392A46E
            endif

		    if (local29 <= 100000)
                goto INSN_18392A471
            endif

		    INSN_18392A46E:
		    ulong local55 = 0

		    INSN_18392A471:
		    ulong local57 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local55, local57, 100000, local58) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18392A4B1:
		endif
        
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18392A506
        endif
		System.Int32 6 = 6

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_18392A506:

		if (item == 0)
            goto INSN_18392A570
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_18392A570
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_18392A570:

		if (item == 0)
            goto INSN_18392A584
        endif
		System.Boolean spiderCocoon_DataShared_Activated = this.SpiderCocoon_DataShared_Activated

		netBuffer.Write(spiderCocoon_DataShared_Activated) //(Boolean value)

		INSN_18392A584:

		if (item == 0)
            goto INSN_18392A5F5
        endif
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_18392A5F5
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_18392A5F5:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18392A63E
        endif

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_18392A63E:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(int322) //(Boolean value)

		if (int322 == 0)
            goto INSN_18392A699
        endif

		netBuffer.Write()
		System.Single single = this.Translation_Value.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Translation_Value.z

		netBuffer.Write(single2) //(Single source)

		INSN_18392A699:
		return
		throw new System.NullReferenceException()

		INSN_18392A6D6:

		INSN_18392A6F6:

		INSN_18392A716:

		INSN_18392A736:

		INSN_18392A756:

		INSN_18392A77C:

		INSN_18392A79C:

		INSN_18392A7BC:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ageibdbfgh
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

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    this.Health_IsDead = boolean5

		    if (boolean != False)

		        System.Single single = netBuffer.ReadFloat()

		        ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		        System.UInt16 _Identifier = modifiableFloat._Identifier
		        this.Health_MaxHealth._Identifier = _Identifier
		    endif
            

		    if (boolean2 == False)
                goto INSN_183929B84
            endif
		    ulong local29 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local29, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_MaxRecoveryHealth = single2

		    INSN_183929B84:

		    if (boolean3 == False)
                goto INSN_183929B99
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183929B99:

		    if (boolean4 == False)
                goto INSN_183929BE4
            endif
		    ulong local34 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local34, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_Value = single3

		    INSN_183929BE4:
		endif
        

		if (local3 == 0)
            goto INSN_183929C20
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_183929C20
        endif
		ulong local40 = 0
		System.Int32 6 = 6

		System.Int32 int32 = netBuffer.ReadRangedInteger(local40, 6) //(Int32 min, Int32 max)
		this.PlacementDestroyData_DestroyReason = int32

		INSN_183929C20:

		if (local3 == 0)
            goto INSN_183929C73
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_183929C73
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.Rotation_Value = single4

		System.Single single5 = netBuffer.ReadFloat()
		this. = single5

		System.Single single6 = netBuffer.ReadFloat()
		this. = single6

		System.Single single7 = netBuffer.ReadFloat()
		this. = single7

		INSN_183929C73:

		if (local3 == 0)
            goto INSN_183929C86
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.SpiderCocoon_DataShared_Activated = boolean8

		INSN_183929C86:

		if (local3 == 0)
            goto INSN_183929CF4
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_183929CF4
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183929CF4:

		if ( == 0)
            goto INSN_183929D20
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_183929D20
        endif
		ulong local64 = 0

		System.Int32 int322 = netBuffer.ReadRangedInteger(local64, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int322

		INSN_183929D20:

		if ( == 0)
            goto INSN_183929D65
        endif

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		if (boolean11 == False)
            goto INSN_183929D65
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.Translation_Value = single8

		System.Single single9 = netBuffer.ReadFloat()
		this.Translation_Value.y = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.Translation_Value.z = single10

		INSN_183929D65:
		return


