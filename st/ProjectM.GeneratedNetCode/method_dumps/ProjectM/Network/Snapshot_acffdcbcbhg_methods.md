Type: Snapshot_acffdcbcbhg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acffdcbcbhg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 19 = 19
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
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)
		          = this.

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18373F5F6
            endif
		    System.Single _Value = this.DynamicCollision_AgainstPlayers_PushStrengthMax._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_18373F5F6:

		    if ( == 0)
                goto INSN_18373F60C
            endif
		    System.Single _Value2 = this.DynamicCollision_AgainstPlayers_PushStrengthMin._Value

		    netBuffer.Write(_Value2) //(Single source)

		    INSN_18373F60C:

		    if ( == 0)
                goto INSN_18373F622
            endif
		    System.Single _Value3 = this.DynamicCollision_AgainstUnits_HardnessThreshold._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_18373F622:

		    if ( == 0)
                goto INSN_18373F638
            endif
		    System.Single _Value4 = this.DynamicCollision_AgainstUnits_PushStrengthMax._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_18373F638:

		    if ( == 0)
                goto INSN_18373F64E
            endif
		    System.Single _Value5 = this.DynamicCollision_AgainstUnits_PushStrengthMin._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_18373F64E:

		    if ( == 0)
                goto INSN_18373F664
            endif
		    System.Single dynamicCollision_AgainstUnits_RadiusVariation = this.DynamicCollision_AgainstUnits_RadiusVariation

		    netBuffer.Write(dynamicCollision_AgainstUnits_RadiusVariation) //(Single source)

		    INSN_18373F664:

		    if ( == 0)
                goto INSN_18373F679
            endif
		    System.Boolean _Value6 = this.DynamicCollision_IsActive._Value

		    netBuffer.Write(_Value6) //(Boolean value)

		    INSN_18373F679:
		endif
        

		if (item == 0)
            goto INSN_18373F6D8
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18373F6D8
        endif

		netBuffer.Write()
		System.Single single = this.LastTranslation_Value.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.LastTranslation_Value.z

		netBuffer.Write(single2) //(Single source)

		INSN_18373F6D8:

		if (item == 0)
            goto INSN_18373F742
        endif
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18373F742
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_18373F742:

		if (item == 0)
            goto INSN_18373F7B3
        endif
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18373F7B3
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_18373F7B3:

		if ( == 0)
            goto INSN_18373F7FC
        endif
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18373F7FC
        endif

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_18373F7FC:

		if ( == 0)
            goto INSN_18373F857
        endif
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_18373F857
        endif

		netBuffer.Write()
		System.Single single3 = this.Translation_Value.y

		netBuffer.Write(single3) //(Single source)
		System.Single single4 = this.Translation_Value.z

		netBuffer.Write(single4) //(Single source)

		INSN_18373F857:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acffdcbcbhg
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

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Single single = netBuffer.ReadFloat()

		        ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		        System.UInt16 _Identifier = modifiableFloat._Identifier
		        this. = _Identifier
		    endif
            

		    if (boolean2 == False)
                goto INSN_18373F0AF
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier2

		    INSN_18373F0AF:

		    if (boolean3 == False)
                goto INSN_18373F0DD
            endif

		    System.Single single3 = netBuffer.ReadFloat()
		    single2 = single3

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single3) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier3

		    INSN_18373F0DD:

		    if (boolean4 == False)
                goto INSN_18373F10B
            endif

		    System.Single single4 = netBuffer.ReadFloat()
		    single2 = single4

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single4) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier4

		    INSN_18373F10B:

		    if (boolean5 == False)
                goto INSN_18373F139
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    single2 = single5

		    ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		    this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier5

		    INSN_18373F139:

		    if ( == 0)
                goto INSN_18373F169
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single2 = single6

		    ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		    this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier6

		    INSN_18373F169:

		    if ( == 0)
                goto INSN_18373F17F
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    this.DynamicCollision_AgainstUnits_RadiusVariation = single7

		    INSN_18373F17F:

		    if ( == 0)
                goto INSN_18373F19D
            endif

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(boolean9) //(Boolean value)
		    this.DynamicCollision_IsActive = modifiableBool

		    INSN_18373F19D:
		endif
        

		if ( == 0)
            goto INSN_18373F1F9
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_18373F1F9
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.LastTranslation_Value = single8

		System.Single single9 = netBuffer.ReadFloat()
		this.LastTranslation_Value.y = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.LastTranslation_Value.z = single10

		INSN_18373F1F9:

		if (local3 == 0)
            goto INSN_18373F248
        endif

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		if (boolean11 == False)
            goto INSN_18373F248
        endif

		System.Single single11 = netBuffer.ReadFloat()
		this.Rotation_Value = single11

		System.Single single12 = netBuffer.ReadFloat()
		this. = single12

		System.Single single13 = netBuffer.ReadFloat()
		this. = single13

		System.Single single14 = netBuffer.ReadFloat()
		this. = single14

		INSN_18373F248:

		if (local3 == 0)
            goto INSN_18373F2B6
        endif

		System.Boolean boolean12 = netBuffer.ReadBoolean()

		if (boolean12 == False)
            goto INSN_18373F2B6
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18373F2B6:

		if (local3 == 0)
            goto INSN_18373F2DF
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		if (boolean13 == False)
            goto INSN_18373F2DF
        endif
		ulong local93 = 0

		System.Int32 int32 = netBuffer.ReadRangedInteger(local93, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int32

		INSN_18373F2DF:

		if (local3 == 0)
            goto INSN_18373F31F
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		if (boolean14 == False)
            goto INSN_18373F31F
        endif

		System.Single single15 = netBuffer.ReadFloat()
		this.Translation_Value = single15

		System.Single single16 = netBuffer.ReadFloat()
		this.Translation_Value.y = single16

		System.Single single17 = netBuffer.ReadFloat()
		this.Translation_Value.z = single17

		INSN_18373F31F:
		return


