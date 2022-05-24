Type: Snapshot_aijfkbhbe


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aijfkbhbe
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 101 = 101
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 24) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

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
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

		[instruction error - managed method being called is null]
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		ulong local36 = 0

		if (item != 0)
		    System.Int32 24 = 24

		    [instruction error - managed method being called is null]
		    System.Int32 25 = 25

		    [instruction error - managed method being called is null]
		    System.Int32 26 = 26

		    [instruction error - managed method being called is null]
		    System.Int32 27 = 27

		    [instruction error - managed method being called is null]
		    System.Int32 28 = 28

		    [instruction error - managed method being called is null]
		    System.Int32 29 = 29

		    [instruction error - managed method being called is null]
		    System.Int32 30 = 30

		    [instruction error - managed method being called is null]
		    System.Int32 31 = 31

		    [instruction error - managed method being called is null]
		    System.Int32 32 = 32

		    [instruction error - managed method being called is null]
		    System.Int32 33 = 33

		    [instruction error - managed method being called is null]
		    System.Int32 34 = 34

		    [instruction error - managed method being called is null]
		    System.Int32 35 = 35

		    [instruction error - managed method being called is null]
		    System.Int32 36 = 36

		    [instruction error - managed method being called is null]
		    System.Int32 37 = 37

		    [instruction error - managed method being called is null]
		    System.Int32 38 = 38

		    [instruction error - managed method being called is null]
		    System.Int32 39 = 39

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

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
                goto INSN_183504C03
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183504C03:

		    if (item == 0)
                goto INSN_183504C4F
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_183504C4F:

		    if (item == 0)
                goto INSN_183504C64
            endif

		    netBuffer.Write()

		    INSN_183504C64:

		    if ( == 0)
                goto INSN_183504EA3
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local36 > abilityBar_Shared_CastTime)
                goto INSN_183504C85
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_183504E33
            endif

		    INSN_183504C85:
		    System.Object[] local80 = new System.Object[4]

		    if (local80 == 0)
                goto INSN_183504CDF
            endif

		    if (local80 == 0)
                goto INSN_18350842B
            endif

		    INSN_183504CDF:
		    local80[0] = local80
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local80 == 0)
                goto INSN_183504D34
            endif

		    if (local80 == 0)
                goto INSN_18350844B
            endif

		    INSN_183504D34:
		    local80[1] = local80

		    if (local84 == 0)
                goto INSN_183504D86
            endif

		    if (local84 == 0)
                goto INSN_18350846B
            endif

		    INSN_183504D86:
		    local80[2] = local84

		    if (local84 == 0)
                goto INSN_183504DD8
            endif

		    if (local84 == 0)
                goto INSN_18350848B
            endif

		    INSN_183504DD8:
		    local80[3] = local84

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local80) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_183504E33:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183504E47
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_183504E4B
            endif

		    INSN_183504E47:

		    INSN_183504E4B:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183504E5E
            endif

		    if (local36 <= 10)
                goto INSN_183504E61
            endif

		    INSN_183504E5E:
		    ulong local92 = 0

		    INSN_183504E61:
		    ulong local93 = 0
		    ulong local94 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local92, local94, 10, local95) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183504EA3:
		    ulong local96 = 0

		    if ( == 0)
                goto INSN_183504EBD
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_183504EBD:

		    if ( == 0)
                goto INSN_1835050F5
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local36 > abilityBar_Shared_GlobalCooldown)
                goto INSN_183504EDC
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_18350508A
            endif

		    INSN_183504EDC:
		    System.Object[] local100 = new System.Object[4]

		    if (local100 == 0)
                goto INSN_183504F36
            endif

		    if (local100 == 0)
                goto INSN_1835084B1
            endif

		    INSN_183504F36:
		    local100[0] = local100
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local100 == 0)
                goto INSN_183504F8B
            endif

		    if (local100 == 0)
                goto INSN_1835084D1
            endif

		    INSN_183504F8B:
		    local100[1] = local100

		    if (local104 == 0)
                goto INSN_183504FDD
            endif

		    if (local104 == 0)
                goto INSN_1835084F1
            endif

		    INSN_183504FDD:
		    local100[2] = local104

		    if (local104 == 0)
                goto INSN_18350502F
            endif

		    if (local104 == 0)
                goto INSN_183508511
            endif

		    INSN_18350502F:
		    local100[3] = local104

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local100) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_18350508A:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18350509E
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_1835050A2
            endif

		    INSN_18350509E:

		    INSN_1835050A2:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1835050B5
            endif

		    if (local36 <= 10)
                goto INSN_1835050B8
            endif

		    INSN_1835050B5:
		    ulong local112 = 0

		    INSN_1835050B8:
		    ulong local113 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local112, local113, 10, local114) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1835050F5:

		    if ( == 0)
                goto INSN_18350510A
            endif

		    netBuffer.Write()

		    INSN_18350510A:

		    if ( == 0)
                goto INSN_18350511F
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_18350511F:

		    if ( == 0)
                goto INSN_183505357
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local36 > abilityBar_Shared_PostCastTime)
                goto INSN_18350513E
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_1835052EC
            endif

		    INSN_18350513E:
		    System.Object[] local120 = new System.Object[4]

		    if (local120 == 0)
                goto INSN_183505198
            endif

		    if (local120 == 0)
                goto INSN_183508531
            endif

		    INSN_183505198:
		    local120[0] = local120
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local120 == 0)
                goto INSN_1835051ED
            endif

		    if (local120 == 0)
                goto INSN_183508557
            endif

		    INSN_1835051ED:
		    local120[1] = local120

		    if (local124 == 0)
                goto INSN_18350523F
            endif

		    if (local124 == 0)
                goto INSN_183508577
            endif

		    INSN_18350523F:
		    local120[2] = local124

		    if (local124 == 0)
                goto INSN_183505291
            endif

		    if (local124 == 0)
                goto INSN_183508597
            endif

		    INSN_183505291:
		    local120[3] = local124

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local120) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_1835052EC:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183505300
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_183505304
            endif

		    INSN_183505300:

		    INSN_183505304:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183505317
            endif

		    if (local36 <= 10)
                goto INSN_18350531A
            endif

		    INSN_183505317:
		    ulong local132 = 0

		    INSN_18350531A:
		    ulong local133 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local132, local133, 10, local134) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183505357:

		    if ( == 0)
                goto INSN_1835053A5
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_1835053A5:

		    if ( == 0)
                goto INSN_1835053BA
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_1835053BA:

		    if ( == 0)
                goto INSN_1835053CF
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_1835053CF:

		    if ( == 0)
                goto INSN_1835053E6
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_1835053E6:

		    if ( == 0)
                goto INSN_1835053FD
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_1835053FD:

		    if ( == 0)
                goto INSN_183505414
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_183505414:
		endif
        

		if ( == 0)
            goto INSN_183505527
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_183505527
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_183505527:

		if (item == 0)
            goto INSN_18350569F
        endif
		System.Int32 40 = 40

		[instruction error - managed method being called is null]
		System.Int32 41 = 41

		[instruction error - managed method being called is null]
		System.Int32 42 = 42

		[instruction error - managed method being called is null]
		System.Int32 43 = 43

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1835055DD
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_1835055DD:

		if (length3 == 0)
            goto INSN_183505629
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_183505629:

		if (length3 == 0)
            goto INSN_18350567B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_18350567B:

		if (length3 == 0)
            goto INSN_18350569F
        endif
		ulong local178 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_18350569F:
		ulong local181 = 0

		if ( == 0)
            goto INSN_183505ECA
        endif
		System.Int32 46 = 46

		[instruction error - managed method being called is null]
		System.Int32 47 = 47

		[instruction error - managed method being called is null]
		length3 = int322

		netBuffer.Write(int322) //(Boolean value)
		int322 = length3

		netBuffer.Write(int322) //(Boolean value)
		System.Boolean aiMove_Shared_HasNextWaypoint = this.AiMove_Shared_HasNextWaypoint

		netBuffer.Write(aiMove_Shared_HasNextWaypoint) //(Boolean value)
		System.Boolean aiMove_Shared_HasWaypoint = this.AiMove_Shared_HasWaypoint

		netBuffer.Write(aiMove_Shared_HasWaypoint) //(Boolean value)

		if (int322 == 0)
            goto INSN_183505AF3
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_1835058ED
        endif
		System.Object[] local191 = new System.Object[4]

		if (local191 == 0)
            goto INSN_183505792
        endif

		if (local191 == 0)
            goto INSN_1835085BD
        endif

		INSN_183505792:
		local191[0] = local191
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1835057E6
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1835085DD
        endif

		INSN_1835057E6:
		local191[1] = aiMove_Shared_NextWaypoint2

		if (local194 == 0)
            goto INSN_183505835
        endif

		if (local194 == 0)
            goto INSN_1835085FD
        endif

		INSN_183505835:
		local191[2] = local194

		if (local196 == 0)
            goto INSN_183505888
        endif

		if (local196 == 0)
            goto INSN_18350861D
        endif

		INSN_183505888:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aijfkbhbe
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 24 = 24
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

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
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

		[instruction error - managed method being called is null]
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Boolean boolean17 = netBuffer.ReadBoolean()

		        ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(boolean17) //(Boolean value)
		        this.AbilityBar_Shared_CanCast = modifiableBool
		    endif
            

		    if (boolean2 == False)
                goto INSN_18350317D
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18350317D:

		    if (boolean3 == False)
                goto INSN_1835031DE
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local77 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835031DE:
		    ulong local78 = 0

		    if (boolean4 == False)
                goto INSN_1835031F6
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1835031F6:

		    if ( == 0)
                goto INSN_183503239
            endif
		    ulong local81 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local81, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_183503239:

		    if ( == 0)
                goto INSN_18350326A
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_18350326A:

		    if ( == 0)
                goto INSN_1835032AE
            endif
		    ulong local88 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local88, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_1835032AE:

		    if ( == 0)
                goto INSN_1835032C3
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_1835032C3:

		    if ( == 0)
                goto INSN_1835032F3
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_1835032F3:

		    if ( == 0)
                goto INSN_183503337
            endif
		    ulong local95 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local95, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_183503337:

		    if ( == 0)
                goto INSN_183503395
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183503395:

		    if ( == 0)
                goto INSN_1835033AA
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_1835033AA:

		    if ( == 0)
                goto INSN_1835033BF
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_1835033BF:

		    if ( == 0)
                goto INSN_1835033F0
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_1835033F0:

		    if ( == 0)
                goto INSN_183503421
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_183503421:

		    if ( == 0)
                goto INSN_183503452
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_183503452:
		endif
        

		if ( == 0)
            goto INSN_183503554
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_183503554
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local129 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local129) //(T elem)
		local5 += 1

		INSN_183503554:

		if ( == 0)
            goto INSN_18350368E
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1835035AE
        endif
		ulong local141 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local141, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_1835035AE:

		if (boolean20 == False)
            goto INSN_18350360E
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18350360E:

		if (boolean21 == False)
            goto INSN_183503671
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183503671:

		if (boolean22 == False)
            goto INSN_18350368E
        endif
		ulong local154 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local154, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_18350368E:

		if ( == 0)
            goto INSN_183503746
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_18350370D
        endif
		ulong local165 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local165, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local168 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local168, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_18350370D:

		if (boolean24 == False)
            goto INSN_183503746
        endif
		ulong local171 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local171, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local174 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local174, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_183503746:

		if ( == 0)
            goto INSN_18350393A
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		boolean21 = boolean29

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean22 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		System.Boolean boolean32 = netBuffer.ReadBoolean()

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1835037F2
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_1835037F2:

		if (boolean24 == False)
            goto INSN_183503827
        endif

		System.Single single9 = netBuffer.ReadFloat()
		single8 = single9

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_183503827:

		if (boolean21 == False)
            goto INSN_18350385C
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single8 = single10

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_18350385C:

		if (boolean22 == False)
            goto INSN_183503891
        endif

		System.Single single11 = netBuffer.ReadFloat()
		single8 = single11

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_183503891:

		if ( == 0)
            goto INSN_1835038C7
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single8 = single12

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_1835038C7:

		if ( == 0)
            goto INSN_1835038FE
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single8 = single13

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_1835038FE:

		if ( == 0)
            goto INSN_183503918
        endif

		System.Single single14 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single14

		INSN_183503918:

		if ( == 0)
            goto INSN_18350393A
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean35) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_18350393A:

		if ( == 0)
            goto INSN_18350397E
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		if (boolean36 == False)
            goto INSN_18350397E
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3213.
		this.FactionReference_FactionGuid._Identifier = int3213

		INSN_18350397E:

		if ( == 0)
            goto INSN_183503ABF
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()
		boolean23 = boolean37

		System.Boolean boolean38 = netBuffer.ReadBoolean()
		boolean21 = boolean38

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		boolean22 = boolean39

		if (boolean23 == False)
            goto INSN_183503A1C
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.FeedableInventory_FeedableInventoryEntity = networkId7

		System.Char char = System.Convert.ToChar({'336' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_183503A1C:

		if (boolean21 == False)
            goto INSN_183503A65
        endif
		ulong local246 = 0

		System.Single single15 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local246, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.FeedableInventory_FeedProgressTime = single15

		INSN_183503A65:

		if (boolean22 == False)
            goto INSN_183503AAE
        endif
		ulong local249 = 0

		System.Single single16 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local249, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.FeedableInventory_FeedTime = single16

		INSN_183503AAE:

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		this.FeedableInventory_IsActive = boolean40

		INSN_183503ABF:

		if ( == 0)
            goto INSN_183503BEF
        endif

		System.Boolean boolean41 = netBuffer.ReadBoolean()

		System.Boolean boolean42 = netBuffer.ReadBoolean()

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean21 = boolean43

		System.Boolean boolean44 = netBuffer.ReadBoolean()
		boolean22 = boolean44

		System.Boolean boolean45 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean45

		if (boolean41 == False)
            goto INSN_183503B45
        endif

		System.Single single17 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single17) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_183503B45:

		if (boolean42 == False)
            goto INSN_183503B8E
        endif
		ulong local269 = 0

		System.Single single18 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local269, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single18

		INSN_183503B8E:

		if (boolean21 == False)
            goto INSN_183503BA6
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_183503BA6:

		if (boolean22 == False)
            goto INSN_183503BEF
        endif
		ulong local273 = 0
		ulong local274 = 0
		System.Int32 2 = 2

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local274, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single19

		INSN_183503BEF:
		ulong local276 = 0

		if ( == 0)
            goto INSN_183503C2A
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		if (boolean46 == False)
            goto INSN_183503C2A
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean47) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_183503C2A:

		if ( == 0)
            goto INSN_183503C50
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		if (boolean48 == False)
            goto INSN_183503C50
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_183503C50:

		if ( == 0)
            goto INSN_183503C68
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean49

		INSN_183503C68:

		if ( == 0)
            goto INSN_183503D0B
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()
		boolean41 = boolean50

		System.Boolean boolean51 = netBuffer.ReadBoolean()
		boolean21 = boolean51

		if (boolean41 == False)
            goto INSN_183503CEC
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.InventoryOwner_ExternalInventoryEntity = networkId8

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183503CEC:

		if (boolean21 == False)
            goto INSN_183503D0B
        endif
		ulong local298 = 0

		System.Int32 int3214 = netBuffer.ReadRangedInteger(local298, 128) //(Int32 min, Int32 max)
		this.InventoryOwner_Slots = int3214

		INSN_183503D0B:

		if ( == 0)
            goto INSN_183503D3B
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()

		if (boolean52 == False)
            goto INSN_183503D3B
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean53) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_183503D3B:

		if ( == 0)
            goto INSN_183503D9B
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		if (boolean54 == False)
            goto INSN_183503D7B
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean56) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_183503D7B:

		if (boolean55 == False)
            goto INSN_183503D9B
        endif

		System.Boolean boolean57 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean57) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_183503D9B:

		if ( == 0)
            goto INSN_183503EAB
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()
		boolean54 = boolean58

		System.Boolean boolean59 = netBuffer.ReadBoolean()
		boolean55 = boolean59

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		boolean21 = boolean60

		if (boolean54 == False)
            goto INSN_183503E12
        endif
		ulong local324 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local324, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Mountable_Acceleration = single20

		INSN_183503E12:

		if (boolean55 == False)
            goto INSN_183503E5C
        endif
		ulong local326 = 0

		System.Single single21 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local326, 40, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Mountable_MaxSpeed = single21

		INSN_183503E5C:

		if (boolean21 == False)
            goto INSN_183503EAB
        endif

		System.Single single22 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, 50, 200, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Mountable_RotationSpeed = single22

		INSN_183503EAB:

		if ( == 0)
            goto INSN_183503F28
        endif

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		boolean54 = boolean61

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		boolean55 = boolean62

		if (boolean54 == False)
            goto INSN_183503EF3
        endif

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean63) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_183503EF3:

		if (boolean55 == False)
            goto INSN_183503F28
        endif

		System.Single single23 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single23) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_183503F28:

		if ( == 0)
            goto INSN_183503F7B
        endif

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		if (boolean64 == False)
            goto INSN_183503F7B
        endif

		Unity.Collections.FixedString64 fixedString64 = netBuffer.ReadFixedString64()
		this.NameableInteractable_Name = constant240
		  = fixedString64.
		this. = single23
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		this.NameableInteractable_Name.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.NameableInteractable_Name.bytes.offset0032.byte0014 = byte00142

		INSN_183503F7B:

		if ( == 0)
            goto INSN_18350413C
        endif

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		boolean54 = boolean65

		System.Boolean boolean66 = netBuffer.ReadBoolean()
		boolean55 = boolean66

		System.Boolean boolean67 = netBuffer.ReadBoolean()
		boolean21 = boolean67

		System.Boolean boolean68 = netBuffer.ReadBoolean()

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		if (boolean54 == False)
            goto INSN_183503FEE
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_183503FEE:

		if (boolean55 == False)
            goto INSN_183504043
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = byte00142

		INSN_183504043:

		if (boolean21 == False)
            goto INSN_183504091
        endif
		ulong local364 = 0

		System.Single single24 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local364, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single24

		INSN_183504091:

		if (boolean68 == False)
            goto INSN_1835040BC
        endif

		System.Single single25 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single25

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single26

		INSN_1835040BC:

		if ( == 0)
            goto INSN_1835040FE
        endif

		INSN_1835040FE:

		if ( == 0)
            goto INSN_18350412B
        endif

		System.Single single27 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single27

		System.Single single28 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single28

		INSN_18350412B:

		System.Boolean boolean71 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean71

		INSN_18350413C:

		if ( == 0)
            goto INSN_1835041E2
        endif

		System.Boolean boolean72 = netBuffer.ReadBoolean()
		boolean54 = boolean72

		System.Boolean boolean73 = netBuffer.ReadBoolean()
		boolean55 = boolean73

		System.Boolean boolean74 = netBuffer.ReadBoolean()
		boolean21 = boolean74

		if (boolean54 == False)
            goto INSN_18350418E
        endif

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean75) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_18350418E:

		if (boolean55 == False)
            goto INSN_1835041AE
        endif

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean76) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_1835041AE:

		if (boolean21 == False)
            goto INSN_1835041E2
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.Stealthable_StealthBushId._Identifier = int3215

		INSN_1835041E2:

		if ( == 0)
            goto INSN_183504395
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()
		boolean54 = boolean77

		System.Boolean boolean78 = netBuffer.ReadBoolean()
		boolean55 = boolean78

		System.Boolean boolean79 = netBuffer.ReadBoolean()
		boolean21 = boolean79

		System.Boolean boolean80 = netBuffer.ReadBoolean()
		boolean68 = boolean80

		System.Boolean boolean81 = netBuffer.ReadBoolean()

		System.Boolean boolean82 = netBuffer.ReadBoolean()

		if (boolean54 == False)
            goto INSN_183504292
        endif
		ulong local408 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local408) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single28
		this.TargetDirection_AimDirection.z = local364

		INSN_183504292:

		if (boolean55 == False)
            goto INSN_1835042B2
        endif

		System.Boolean boolean83 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean83) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_1835042B2:

		if (boolean21 == False)
            goto INSN_1835042FD
        endif
		ulong local414 = 0
		ulong local415 = 0

		System.Single single29 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local415, 5000, local414) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single29

		INSN_1835042FD:

		if (boolean68 == False)
            goto INSN_183504352
        endif
		ulong local419 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local419) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single29
		this.TargetDirection_Direction.z = local415

		INSN_183504352:

		if ( == 0)
            goto INSN_183504373
        endif

		System.Boolean boolean84 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean84) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_183504373:

		if ( == 0)
            goto INSN_183504395
        endif

		System.Boolean boolean85 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean85) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_183504395:

		if ( == 0)
            goto INSN_183504418
        endif

		System.Boolean boolean86 = netBuffer.ReadBoolean()

		if (boolean86 == False)
            goto INSN_183504418
        endif

		ProjectM.Network.NetworkId networkId9 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId9

		System.Char char2 = System.Convert.ToChar({'338' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_183504418:

		if ( == 0)
            goto INSN_18350444F
        endif

		System.Boolean boolean87 = netBuffer.ReadBoolean()

		if (boolean87 == False)
            goto INSN_18350444F
        endif
		ulong local440 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local440, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3216

		INSN_18350444F:

		if ( == 0)
            goto INSN_18350447E
        endif

		System.Boolean boolean88 = netBuffer.ReadBoolean()

		if (boolean88 == False)
            goto INSN_18350447E
        endif
		ulong local445 = 0

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local445, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int3217

		INSN_18350447E:

		if ( == 0)
            goto INSN_1835044F2
        endif

		System.Boolean boolean89 = netBuffer.ReadBoolean()

		System.Boolean boolean90 = netBuffer.ReadBoolean()

		if (boolean89 == False)
            goto INSN_1835044BD
        endif

		System.Boolean boolean91 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool13 = ProjectM.ModifiableBool.ForceSet(boolean91) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool13

		INSN_1835044BD:

		if (boolean90 == False)
            goto INSN_1835044F2
        endif

		System.Single single30 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.ForceSet(single30) //(Single value)
		System.UInt16 _Identifier13 = modifiableFloat13._Identifier
		this.Vision_Range._Identifier = _Identifier13

		INSN_1835044F2:
		return


