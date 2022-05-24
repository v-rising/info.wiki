Type: Snapshot_acgchdfhdbe


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acgchdfhdbe
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 21 = 21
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
                goto INSN_183747247
            endif

		    netBuffer.Write()

		    INSN_183747247:

		    if (item == 0)
                goto INSN_183747293
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_183747293:
		endif
        

		if (item == 0)
            goto INSN_183747316
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_183747316
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_183747316:

		if (item == 0)
            goto INSN_183747387
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_183747387
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_183747387:

		if (item == 0)
            goto INSN_183747606
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_183747606
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local45 = 0

		if (local45 > lifeTime_Duration)
            goto INSN_1837473F7
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_183747599
        endif

		INSN_1837473F7:
		System.Object[] local46 = new System.Object[4]

		if (local46 == 0)
            goto INSN_18374744B
        endif

		if (local46 == 0)
            goto INSN_18374786B
        endif

		INSN_18374744B:
		local46[0] = local46

		if (local46 == 0)
            goto INSN_18374749E
        endif

		if (local46 == 0)
            goto INSN_18374788B
        endif

		INSN_18374749E:
		local46[1] = local46

		if (local46 == 0)
            goto INSN_1837474EE
        endif

		if (local46 == 0)
            goto INSN_1837478AB
        endif

		INSN_1837474EE:
		local46[2] = local46

		if (local46 == 0)
            goto INSN_18374753E
        endif

		if (local46 == 0)
            goto INSN_1837478CB
        endif

		INSN_18374753E:
		local46[3] = local46

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local46) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_183747599:
		local48 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1837475AC
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_1837475AF
        endif

		INSN_1837475AC:

		INSN_1837475AF:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1837475C3
        endif

		if (local45 <= 10000)
            goto INSN_1837475C6
        endif

		INSN_1837475C3:
		ulong local55 = 0

		INSN_1837475C6:
		ulong local57 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local55, local57, 10000, local58) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183747606:

		if ( == 0)
            goto INSN_183747671
        endif
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_183747671
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_183747671:

		if ( == 0)
            goto INSN_183747686
        endif
		System.Boolean script_Siphon_Blood_Buff_DataShared_ImmaterialActive = this.Script_Siphon_Blood_Buff_DataShared_ImmaterialActive

		netBuffer.Write(script_Siphon_Blood_Buff_DataShared_ImmaterialActive) //(Boolean value)

		INSN_183747686:

		if ( == 0)
            goto INSN_1837476F8
        endif
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_1837476F8
        endif
		ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1837476F8:

		if ( == 0)
            goto INSN_18374776A
        endif
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_18374776A
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_18374776A:

		if ( == 0)
            goto INSN_183747838
        endif
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_1837477EC
        endif

		netBuffer.Write()
		System.Single single = this.TravelToTarget_EndPositionTarget.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.TravelToTarget_EndPositionTarget.z

		netBuffer.Write(single2) //(Single source)

		INSN_1837477EC:

		if (boolean2 == False)
            goto INSN_183747838
        endif
		ProjectM.Network.NetworkId travelToTarget_Target = this.TravelToTarget_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, travelToTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_183747838:
		return
		throw new System.NullReferenceException()

		INSN_18374786B:

		INSN_18374788B:

		INSN_1837478AB:

		INSN_1837478CB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acgchdfhdbe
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
                goto INSN_183746C7A
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183746C7A:

		    if (boolean3 == False)
                goto INSN_183746CAB
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_183746CAB:
		endif
        

		if (local3 == 0)
            goto INSN_183746D23
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_183746D23
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]
		ulong local34 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_183746D23:
		ulong local35 = 0

		if (local3 == 0)
            goto INSN_183746D6D
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_183746D6D
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_183746D6D:

		if (local3 == 0)
            goto INSN_183746DCA
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_183746DCA
        endif
		ulong local42 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local42, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_183746DCA:

		if ( == 0)
            goto INSN_183746E1F
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_183746E1F
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.Rotation_Value = single2

		System.Single single3 = netBuffer.ReadFloat()
		this. = single3

		System.Single single4 = netBuffer.ReadFloat()
		this. = single4

		System.Single single5 = netBuffer.ReadFloat()
		this. = single5

		INSN_183746E1F:

		if ( == 0)
            goto INSN_183746E34
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.Script_Siphon_Blood_Buff_DataShared_ImmaterialActive = boolean8

		INSN_183746E34:

		if ( == 0)
            goto INSN_183746E75
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_183746E75
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpellTarget_Target = networkId4

		INSN_183746E75:

		if ( == 0)
            goto INSN_183746EE1
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_183746EE1
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183746EE1:

		if ( == 0)
            goto INSN_183746F96
        endif

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		System.Boolean boolean12 = netBuffer.ReadBoolean()

		if (boolean11 == False)
            goto INSN_183746F3A
        endif

		System.Single single6 = netBuffer.ReadFloat()
		this.TravelToTarget_EndPositionTarget = single6

		System.Single single7 = netBuffer.ReadFloat()
		this.TravelToTarget_EndPositionTarget.y = single7

		System.Single single8 = netBuffer.ReadFloat()
		this.TravelToTarget_EndPositionTarget.z = single8

		INSN_183746F3A:

		if (boolean12 == False)
            goto INSN_183746F96
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.TravelToTarget_Target = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183746F96:
		return


