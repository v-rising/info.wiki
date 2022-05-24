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
                goto INSN_184259AAA
            endif
		    System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		    if (local27 > health_MaxRecoveryHealth)
                goto INSN_18425989B
            endif

		    if (health_MaxRecoveryHealth <= 100000)
                goto INSN_184259A3D
            endif

		    INSN_18425989B:
		    System.Object[] local29 = new System.Object[4]

		    if (local29 == 0)
                goto INSN_1842598EF
            endif

		    if (local29 == 0)
                goto INSN_184259EB5
            endif

		    INSN_1842598EF:
		    local29[0] = local29

		    if (local29 == 0)
                goto INSN_184259942
            endif

		    if (local29 == 0)
                goto INSN_184259ED5
            endif

		    INSN_184259942:
		    local29[1] = local29

		    if (local29 == 0)
                goto INSN_184259992
            endif

		    if (local29 == 0)
                goto INSN_184259EF5
            endif

		    INSN_184259992:
		    local29[2] = local29

		    if (local29 == 0)
                goto INSN_1842599E2
            endif

		    if (local29 == 0)
                goto INSN_184259F15
            endif

		    INSN_1842599E2:
		    local29[3] = local29

		    System.String string = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local29) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		    INSN_184259A3D:
		    local31 = health_MaxRecoveryHealth2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184259A50
            endif

		    if (health_MaxRecoveryHealth2 <= 100000)
                goto INSN_184259A53
            endif

		    INSN_184259A50:

		    INSN_184259A53:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184259A67
            endif

		    if (local27 <= 100000)
                goto INSN_184259A6A
            endif

		    INSN_184259A67:
		    ulong local38 = 0

		    INSN_184259A6A:
		    ulong local40 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local38, local40, 100000, local41) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184259AAA:

		    if (item == 0)
                goto INSN_184259ABF
            endif

		    netBuffer.Write(local38) //(Double source)

		    INSN_184259ABF:

		    if (item == 0)
                goto INSN_184259CEB
            endif
		    System.Single health_Value = this.Health_Value

		    if (local27 > health_Value)
                goto INSN_184259ADC
            endif

		    if (health_Value <= 100000)
                goto INSN_184259C7E
            endif

		    INSN_184259ADC:
		    System.Object[] local44 = new System.Object[4]

		    if (local44 == 0)
                goto INSN_184259B30
            endif

		    if (local44 == 0)
                goto INSN_184259F35
            endif

		    INSN_184259B30:
		    local44[0] = local44

		    if (local44 == 0)
                goto INSN_184259B83
            endif

		    if (local44 == 0)
                goto INSN_184259F5B
            endif

		    INSN_184259B83:
		    local44[1] = local44

		    if (local44 == 0)
                goto INSN_184259BD3
            endif

		    if (local44 == 0)
                goto INSN_184259F7B
            endif

		    INSN_184259BD3:
		    local44[2] = local44

		    if (local44 == 0)
                goto INSN_184259C23
            endif

		    if (local44 == 0)
                goto INSN_184259F9B
            endif

		    INSN_184259C23:
		    local44[3] = local44

		    System.String string2 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local44) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single health_Value2 = this.Health_Value

		    INSN_184259C7E:
		    local46 = health_Value2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184259C91
            endif

		    if (health_Value2 <= 100000)
                goto INSN_184259C94
            endif

		    INSN_184259C91:

		    INSN_184259C94:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184259CA8
            endif

		    if (local27 <= 100000)
                goto INSN_184259CAB
            endif

		    INSN_184259CA8:
		    ulong local53 = 0

		    INSN_184259CAB:
		    ulong local55 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local53, local55, 100000, local56) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184259CEB:
		endif
        
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184259D65
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_184259D65:

		if (item == 0)
            goto INSN_184259DD6
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184259DD6
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184259DD6:

		if (item == 0)
            goto INSN_184259E1E
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184259E1E
        endif

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_184259E1E:

		if (item == 0)
            goto INSN_184259E78
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_184259E78
        endif

		netBuffer.Write()
		System.Single single = this.Translation_Value.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Translation_Value.z

		netBuffer.Write(single2) //(Single source)

		INSN_184259E78:
		return
		throw new System.NullReferenceException()

		INSN_184259EB5:

		INSN_184259ED5:

		INSN_184259EF5:

		INSN_184259F15:

		INSN_184259F35:

		INSN_184259F5B:

		INSN_184259F7B:

		INSN_184259F9B:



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
                goto INSN_18425942A
            endif
		    ulong local27 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local27, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_MaxRecoveryHealth = single2

		    INSN_18425942A:

		    if (boolean3 == False)
                goto INSN_18425943F
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18425943F:

		    if (boolean4 == False)
                goto INSN_18425948A
            endif
		    ulong local32 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local32, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_Value = single3

		    INSN_18425948A:
		endif
        

		if (local3 == 0)
            goto INSN_1842594F1
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1842594F1
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.Rotation_Value = single4

		System.Single single5 = netBuffer.ReadFloat()
		this. = single5

		System.Single single6 = netBuffer.ReadFloat()
		this. = single6

		System.Single single7 = netBuffer.ReadFloat()
		this. = single7

		INSN_1842594F1:

		if (local3 == 0)
            goto INSN_18425955F
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_18425955F
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18425955F:

		if (local3 == 0)
            goto INSN_184259589
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_184259589
        endif
		ulong local55 = 0

		System.Int32 int32 = netBuffer.ReadRangedInteger(local55, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int32

		INSN_184259589:

		if (local3 == 0)
            goto INSN_1842595CC
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_1842595CC
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.Translation_Value = single8

		System.Single single9 = netBuffer.ReadFloat()
		this.Translation_Value.y = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.Translation_Value.z = single10

		INSN_1842595CC:
		return


