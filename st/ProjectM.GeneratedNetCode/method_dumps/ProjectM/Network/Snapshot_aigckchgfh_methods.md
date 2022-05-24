Type: Snapshot_aigckchgfh


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aigckchgfh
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

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_183502726
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_183502726
            endif
		    System.Boolean _Value = this.IsSpellControlled_Value._Value

		    netBuffer.Write(_Value) //(Boolean value)

		    INSN_183502726:

		    if (item == 0)
                goto INSN_183502790
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_183502790
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_183502790:

		    if (item == 0)
                goto INSN_183502B8C
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1835028CD
            endif
		    ulong local46 = 0
		    System.Int32 12 = 12

		    ProjectM.Network.NetworkSync.WriteDirection2D()

		    INSN_1835028CD:

		    if (item == 0)
                goto INSN_1835028E3
            endif
		    System.Boolean _Value2 = this.TargetDirection_CanRotate._Value

		    netBuffer.Write(_Value2) //(Boolean value)

		    INSN_1835028E3:

		    if (item == 0)
                goto INSN_183502B15
            endif
		    System.Single targetDirection_DefaultRotationSpeed = this.TargetDirection_DefaultRotationSpeed
		    ulong local52 = 0

		    if (local52 > targetDirection_DefaultRotationSpeed)
                goto INSN_18350290C
            endif

		    if (targetDirection_DefaultRotationSpeed <= 5000)
                goto INSN_183502AAE
            endif

		    INSN_18350290C:
		    System.Object[] local53 = new System.Object[4]

		    if (local53 == 0)
                goto INSN_183502960
            endif

		    if (local53 == 0)
                goto INSN_183502CDF
            endif

		    INSN_183502960:
		    local53[0] = local53
		    System.Single targetDirection_DefaultRotationSpeed2 = this.TargetDirection_DefaultRotationSpeed

		    if (local53 == 0)
                goto INSN_1835029B3
            endif

		    if (local53 == 0)
                goto INSN_183502CFF
            endif

		    INSN_1835029B3:
		    local53[1] = local53

		    if (local53 == 0)
                goto INSN_183502A03
            endif

		    if (local53 == 0)
                goto INSN_183502D1F
            endif

		    INSN_183502A03:
		    local53[2] = local53

		    if (local53 == 0)
                goto INSN_183502A53
            endif

		    if (local53 == 0)
                goto INSN_183502D3F
            endif

		    INSN_183502A53:
		    local53[3] = local53

		    System.String string = System.String.Format("Synced Float '(float)TargetDirection_DefaultRotationSpeed' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local53) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single targetDirection_DefaultRotationSpeed3 = this.TargetDirection_DefaultRotationSpeed

		    INSN_183502AAE:
		    targetDirection_DefaultRotationSpeed2 = targetDirection_DefaultRotationSpeed3

		    System.Boolean isNaN = System.Single.IsNaN(targetDirection_DefaultRotationSpeed2) //(Single f)

		    if (isNaN != False)
                goto INSN_183502AC1
            endif

		    if (targetDirection_DefaultRotationSpeed3 <= 5000)
                goto INSN_183502AC4
            endif

		    INSN_183502AC1:

		    INSN_183502AC4:
		    ulong local62 = 0

		    System.Boolean isNaN2 = System.Single.IsNaN(5000) //(Single f)

		    if (isNaN2 != False)
                goto INSN_183502AD8
            endif

		    if (local52 <= 5000)
                goto INSN_183502ADB
            endif

		    INSN_183502AD8:
		    ulong local64 = 0

		    INSN_183502ADB:
		    ulong local65 = 0
		    ulong local66 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local64, local66, 5000, local65) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183502B15:

		    if (item == 0)
                goto INSN_183502B62
            endif
		    ulong local69 = 0
		    System.Int32 12 = 12

		    ProjectM.Network.NetworkSync.WriteDirection2D(netBuffer, local62, 12, local69) //(NetBufferOut& netBuffer, float2& direction, Int32 numOfBits, Boolean canBeZero)

		    INSN_183502B62:
		    System.Boolean _Value3 = this.TargetDirection_ForceRotateTowardsMovement._Value

		    netBuffer.Write(_Value3) //(Boolean value)
		    System.Boolean _Value4 = this.TargetDirection_RotateTowardsMouse._Value

		    netBuffer.Write(_Value4) //(Boolean value)

		    INSN_183502B8C:
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]

		    netBuffer.Write(isNaN2) //(Boolean value)

		    if (isNaN2 == False)
                goto INSN_183502BFE
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183502BFE:
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_183502C47
            endif

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_183502C47:
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_183502CA2
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_183502CA2:
		    return
		    throw new System.NullReferenceException()

		    INSN_183502CDF:

		    INSN_183502CFF:

		    INSN_183502D1F:

		    INSN_183502D3F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aigckchgfh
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

		    if (boolean != False)

		        System.Double double = netBuffer.ReadDouble()
		    endif
            

		    if (local3 == 0)
                goto INSN_183502202
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_183502202
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(boolean3) //(Boolean value)
		    this.IsSpellControlled_Value = modifiableBool

		    INSN_183502202:

		    if (local3 == 0)
                goto INSN_183502251
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_183502251
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.Rotation_Value = single

		    System.Single single2 = netBuffer.ReadFloat()
		    this. = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this. = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this. = single4

		    INSN_183502251:

		    if (local3 == 0)
                goto INSN_1835023F1
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1835022FB
            endif
		    ulong local47 = 0
		    System.Int32 12 = 12

		    Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local47) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		    this.TargetDirection_AimDirection = float2
		    this.TargetDirection_AimDirection.z = 0

		    INSN_1835022FB:

		    if (boolean6 == False)
                goto INSN_183502317
            endif

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean11) //(Boolean value)
		    this.TargetDirection_CanRotate = modifiableBool2

		    INSN_183502317:

		    if (boolean7 == False)
                goto INSN_18350235E
            endif
		    ulong local53 = 0
		    ulong local54 = 0

		    System.Single single5 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local54, 5000, local53) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.TargetDirection_DefaultRotationSpeed = single5

		    INSN_18350235E:

		    if (boolean8 == False)
                goto INSN_1835023AE
            endif
		    ulong local58 = 0
		    System.Int32 12 = 12

		    Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local58) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		    this.TargetDirection_Direction = float22
		    this.TargetDirection_Direction.z = 0

		    INSN_1835023AE:

		    if (boolean9 == False)
                goto INSN_1835023CA
            endif

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean12) //(Boolean value)
		    this.TargetDirection_ForceRotateTowardsMovement = modifiableBool3

		    INSN_1835023CA:

		    if ( == 0)
                goto INSN_1835023E8
            endif

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean13) //(Boolean value)
		    this.TargetDirection_RotateTowardsMouse = modifiableBool4

		    INSN_1835023E8:

		    INSN_1835023F1:

		    if ( == 0)
                goto INSN_183502461
            endif

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    if (boolean14 == False)
                goto INSN_183502461
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    System.Char char = System.Convert.ToChar({'329' (constant value of type System.UInt16)}) //(UInt16 value)

		    .AddOrUpdateComponentWeakRef()

		    INSN_183502461:

		    if (local3 == 0)
                goto INSN_18350248A
            endif

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    if (boolean15 == False)
                goto INSN_18350248A
            endif
		    ulong local79 = 0

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local79, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int32

		    INSN_18350248A:

		    if ( == 0)
                goto INSN_1835024CC
            endif

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    if (boolean16 == False)
                goto INSN_1835024CC
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.Translation_Value = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single8

		    INSN_1835024CC:
		    return


