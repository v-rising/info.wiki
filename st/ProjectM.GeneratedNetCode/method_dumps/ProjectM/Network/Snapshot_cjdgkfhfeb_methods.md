Type: Snapshot_cjdgkfhfeb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjdgkfhfeb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 14 = 14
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
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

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
            
		    ulong local27 = 0

		    if (item == 0)
                goto INSN_182A323AA
            endif
		    System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		    if (local27 > health_MaxRecoveryHealth)
                goto INSN_182A3219B
            endif

		    if (health_MaxRecoveryHealth <= 100000)
                goto INSN_182A3233D
            endif

		    INSN_182A3219B:
		    System.Object[] local29 = new System.Object[4]

		    if (local29 == 0)
                goto INSN_182A321EF
            endif

		    if (local29 == 0)
                goto INSN_182A327B5
            endif

		    INSN_182A321EF:
		    local29[0] = local29

		    if (local29 == 0)
                goto INSN_182A32242
            endif

		    if (local29 == 0)
                goto INSN_182A327D5
            endif

		    INSN_182A32242:
		    local29[1] = local29

		    if (local29 == 0)
                goto INSN_182A32292
            endif

		    if (local29 == 0)
                goto INSN_182A327F5
            endif

		    INSN_182A32292:
		    local29[2] = local29

		    if (local29 == 0)
                goto INSN_182A322E2
            endif

		    if (local29 == 0)
                goto INSN_182A32815
            endif

		    INSN_182A322E2:
		    local29[3] = local29

		    System.String string = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local29) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		    INSN_182A3233D:
		    local31 = health_MaxRecoveryHealth2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_182A32350
            endif

		    if (health_MaxRecoveryHealth2 <= 100000)
                goto INSN_182A32353
            endif

		    INSN_182A32350:

		    INSN_182A32353:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_182A32367
            endif

		    if (local27 <= 100000)
                goto INSN_182A3236A
            endif

		    INSN_182A32367:
		    ulong local38 = 0

		    INSN_182A3236A:
		    ulong local40 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local38, local40, 100000, local41) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182A323AA:

		    if (item == 0)
                goto INSN_182A323BF
            endif

		    netBuffer.Write(local38) //(Double source)

		    INSN_182A323BF:

		    if (item == 0)
                goto INSN_182A325EB
            endif
		    System.Single health_Value = this.Health_Value

		    if (local27 > health_Value)
                goto INSN_182A323DC
            endif

		    if (health_Value <= 100000)
                goto INSN_182A3257E
            endif

		    INSN_182A323DC:
		    System.Object[] local44 = new System.Object[4]

		    if (local44 == 0)
                goto INSN_182A32430
            endif

		    if (local44 == 0)
                goto INSN_182A32835
            endif

		    INSN_182A32430:
		    local44[0] = local44

		    if (local44 == 0)
                goto INSN_182A32483
            endif

		    if (local44 == 0)
                goto INSN_182A3285B
            endif

		    INSN_182A32483:
		    local44[1] = local44

		    if (local44 == 0)
                goto INSN_182A324D3
            endif

		    if (local44 == 0)
                goto INSN_182A3287B
            endif

		    INSN_182A324D3:
		    local44[2] = local44

		    if (local44 == 0)
                goto INSN_182A32523
            endif

		    if (local44 == 0)
                goto INSN_182A3289B
            endif

		    INSN_182A32523:
		    local44[3] = local44

		    System.String string2 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local44) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single health_Value2 = this.Health_Value

		    INSN_182A3257E:
		    local46 = health_Value2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_182A32591
            endif

		    if (health_Value2 <= 100000)
                goto INSN_182A32594
            endif

		    INSN_182A32591:

		    INSN_182A32594:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_182A325A8
            endif

		    if (local27 <= 100000)
                goto INSN_182A325AB
            endif

		    INSN_182A325A8:
		    ulong local53 = 0

		    INSN_182A325AB:
		    ulong local55 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local53, local55, 100000, local56) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182A325EB:
		endif
        
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_182A32665
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_182A32665:

		if (item == 0)
            goto INSN_182A326D6
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_182A326D6
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_182A326D6:

		if (item == 0)
            goto INSN_182A3271E
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_182A3271E
        endif

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_182A3271E:

		if (item == 0)
            goto INSN_182A32778
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_182A32778
        endif

		netBuffer.Write()
		System.Single single = this.Translation_Value.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Translation_Value.z

		netBuffer.Write(single2) //(Single source)

		INSN_182A32778:
		return
		throw new System.NullReferenceException()

		INSN_182A327B5:

		INSN_182A327D5:

		INSN_182A327F5:

		INSN_182A32815:

		INSN_182A32835:

		INSN_182A3285B:

		INSN_182A3287B:

		INSN_182A3289B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjdgkfhfeb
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

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    this.Health_IsDead = boolean5

		    if (boolean != False)

		        System.Single single = netBuffer.ReadFloat()

		        ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		        System.UInt16 _Identifier = modifiableFloat._Identifier
		        this.Health_MaxHealth._Identifier = _Identifier
		    endif
            

		    if (boolean2 == False)
                goto INSN_182A31D2A
            endif
		    ulong local27 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local27, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_MaxRecoveryHealth = single2

		    INSN_182A31D2A:

		    if (boolean3 == False)
                goto INSN_182A31D3F
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_182A31D3F:

		    if (boolean4 == False)
                goto INSN_182A31D8A
            endif
		    ulong local32 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local32, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_Value = single3

		    INSN_182A31D8A:
		endif
        

		if (local3 == 0)
            goto INSN_182A31DF1
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_182A31DF1
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.Rotation_Value = single4

		System.Single single5 = netBuffer.ReadFloat()
		this. = single5

		System.Single single6 = netBuffer.ReadFloat()
		this. = single6

		System.Single single7 = netBuffer.ReadFloat()
		this. = single7

		INSN_182A31DF1:

		if (local3 == 0)
            goto INSN_182A31E5F
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_182A31E5F
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182A31E5F:

		if (local3 == 0)
            goto INSN_182A31E89
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_182A31E89
        endif
		ulong local55 = 0

		System.Int32 int32 = netBuffer.ReadRangedInteger(local55, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int32

		INSN_182A31E89:

		if (local3 == 0)
            goto INSN_182A31ECC
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_182A31ECC
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.Translation_Value = single8

		System.Single single9 = netBuffer.ReadFloat()
		this.Translation_Value.y = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.Translation_Value.z = single10

		INSN_182A31ECC:
		return


