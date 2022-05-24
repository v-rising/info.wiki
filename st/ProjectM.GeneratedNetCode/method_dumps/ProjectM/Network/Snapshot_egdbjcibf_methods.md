Type: Snapshot_egdbjcibf


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_egdbjcibf
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 20 = 20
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

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    endif
            

		    if (item == 0)
                goto INSN_1838091B7
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1838091B7
            endif
		    ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1838091B7:

		    if (item == 0)
                goto INSN_183809228
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean2) //(Boolean value)

		    if (boolean2 == False)
                goto INSN_183809228
            endif
		    ProjectM.Network.NetworkId castleRoomConnection_RoomEntity = this.CastleRoomConnection_RoomEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleRoomConnection_RoomEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_183809228:

		    if (item == 0)
                goto INSN_183809262
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_183809262
            endif

		    netBuffer.Write(boolean3) //(Double source)

		    INSN_183809262:

		    if ( == 0)
                goto INSN_183809277
            endif
		    System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		    netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		    INSN_183809277:

		    if ( == 0)
                goto INSN_1838093AC
            endif
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    netBuffer.Write(boolean3) //(Boolean value)

		    netBuffer.Write(boolean3) //(Boolean value)

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_18380931F
            endif
		    System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		    netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		    INSN_18380931F:

		    if (boolean3 == False)
                goto INSN_183809344
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_183809344:

		    if (boolean3 == False)
                goto INSN_183809365
            endif
		    System.Int32 3 = 3

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_183809365:

		    if (boolean3 == False)
                goto INSN_18380939D
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_18380939D:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		    INSN_1838093AC:

		    if ( == 0)
                goto INSN_18380941E
            endif
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_18380941E
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_18380941E:

		    if ( == 0)
                goto INSN_183809467
            endif
		    System.Int32 19 = 19

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean4) //(Boolean value)

		    if (boolean4 == False)
                goto INSN_183809467
            endif

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_183809467:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_egdbjcibf
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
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

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.CastleFloorRoof_RoofEntity = networkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    endif
            

		    if (local3 == 0)
                goto INSN_183808CDC
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_183808CDC
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleHeartConnection_CastleHeartEntity = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183808CDC:

		    if (local3 == 0)
                goto INSN_183808D4A
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_183808D4A
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleRoomConnection_RoomEntity = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183808D4A:

		    if (local3 == 0)
                goto INSN_183808D72
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_183808D72
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183808D72:

		    if ( == 0)
                goto INSN_183808D8A
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    this.DismantleDestroyData_WasDismantled = boolean5

		    INSN_183808D8A:

		    if ( == 0)
                goto INSN_183808E6C
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_183808DDE
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single

		    INSN_183808DDE:

		    if (boolean7 == False)
                goto INSN_183808E03
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		    INSN_183808E03:

		    if (boolean8 == False)
                goto INSN_183808E1D
            endif
		    ulong local57 = 0
		    System.Int32 3 = 3

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local57, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int32

		    INSN_183808E1D:

		    if (boolean9 == False)
                goto INSN_183808E5E
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant73

		    INSN_183808E5E:

		    System.Boolean boolean10 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean10

		    INSN_183808E6C:

		    if ( == 0)
                goto INSN_183808EE9
            endif

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    if (boolean11 == False)
                goto INSN_183808EE9
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183808EE9:

		    if ( == 0)
                goto INSN_183808F2A
            endif

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    if (boolean12 == False)
                goto INSN_183808F2A
            endif
		    ulong local73 = 0

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local73, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int322

		    INSN_183808F2A:
		    return


