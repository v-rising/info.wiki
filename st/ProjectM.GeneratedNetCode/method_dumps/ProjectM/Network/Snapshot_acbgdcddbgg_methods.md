Type: Snapshot_acbgdcddbgg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acbgdcddbgg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 97 = 97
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
                goto INSN_181BAD1BD
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_181BAD1BD:

		    if (item == 0)
                goto INSN_181BAD209
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_181BAD209:

		    if (item == 0)
                goto INSN_181BAD21E
            endif

		    netBuffer.Write()

		    INSN_181BAD21E:

		    if ( == 0)
                goto INSN_181BAD45D
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local36 > abilityBar_Shared_CastTime)
                goto INSN_181BAD245
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_181BAD3ED
            endif

		    INSN_181BAD245:
		    System.Object[] local80 = new System.Object[4]

		    if (local80 == 0)
                goto INSN_181BAD299
            endif

		    if (local80 == 0)
                goto INSN_181BB0213
            endif

		    INSN_181BAD299:
		    local80[0] = local80
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local80 == 0)
                goto INSN_181BAD2EE
            endif

		    if (local80 == 0)
                goto INSN_181BB0233
            endif

		    INSN_181BAD2EE:
		    local80[1] = local80

		    if (local84 == 0)
                goto INSN_181BAD340
            endif

		    if (local84 == 0)
                goto INSN_181BB0253
            endif

		    INSN_181BAD340:
		    local80[2] = local84

		    if (local84 == 0)
                goto INSN_181BAD392
            endif

		    if (local84 == 0)
                goto INSN_181BB0273
            endif

		    INSN_181BAD392:
		    local80[3] = local84

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local80) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_181BAD3ED:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_181BAD401
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_181BAD405
            endif

		    INSN_181BAD401:

		    INSN_181BAD405:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_181BAD418
            endif

		    if (local36 <= 10)
                goto INSN_181BAD41B
            endif

		    INSN_181BAD418:
		    ulong local92 = 0

		    INSN_181BAD41B:
		    ulong local93 = 0
		    ulong local94 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local92, local94, 10, local95) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_181BAD45D:
		    ulong local96 = 0

		    if ( == 0)
                goto INSN_181BAD477
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_181BAD477:

		    if ( == 0)
                goto INSN_181BAD6A9
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local36 > abilityBar_Shared_GlobalCooldown)
                goto INSN_181BAD496
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_181BAD63E
            endif

		    INSN_181BAD496:
		    System.Object[] local100 = new System.Object[4]

		    if (local100 == 0)
                goto INSN_181BAD4EA
            endif

		    if (local100 == 0)
                goto INSN_181BB0299
            endif

		    INSN_181BAD4EA:
		    local100[0] = local100
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local100 == 0)
                goto INSN_181BAD53F
            endif

		    if (local100 == 0)
                goto INSN_181BB02B9
            endif

		    INSN_181BAD53F:
		    local100[1] = local100

		    if (local104 == 0)
                goto INSN_181BAD591
            endif

		    if (local104 == 0)
                goto INSN_181BB02D9
            endif

		    INSN_181BAD591:
		    local100[2] = local104

		    if (local104 == 0)
                goto INSN_181BAD5E3
            endif

		    if (local104 == 0)
                goto INSN_181BB02F9
            endif

		    INSN_181BAD5E3:
		    local100[3] = local104

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local100) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_181BAD63E:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_181BAD652
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_181BAD656
            endif

		    INSN_181BAD652:

		    INSN_181BAD656:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_181BAD669
            endif

		    if (local36 <= 10)
                goto INSN_181BAD66C
            endif

		    INSN_181BAD669:
		    ulong local112 = 0

		    INSN_181BAD66C:
		    ulong local113 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local112, local113, 10, local114) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_181BAD6A9:

		    if ( == 0)
                goto INSN_181BAD6BE
            endif

		    netBuffer.Write()

		    INSN_181BAD6BE:

		    if ( == 0)
                goto INSN_181BAD6D3
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_181BAD6D3:

		    if ( == 0)
                goto INSN_181BAD905
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local36 > abilityBar_Shared_PostCastTime)
                goto INSN_181BAD6F2
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_181BAD89A
            endif

		    INSN_181BAD6F2:
		    System.Object[] local120 = new System.Object[4]

		    if (local120 == 0)
                goto INSN_181BAD746
            endif

		    if (local120 == 0)
                goto INSN_181BB0319
            endif

		    INSN_181BAD746:
		    local120[0] = local120
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local120 == 0)
                goto INSN_181BAD79B
            endif

		    if (local120 == 0)
                goto INSN_181BB033F
            endif

		    INSN_181BAD79B:
		    local120[1] = local120

		    if (local124 == 0)
                goto INSN_181BAD7ED
            endif

		    if (local124 == 0)
                goto INSN_181BB035F
            endif

		    INSN_181BAD7ED:
		    local120[2] = local124

		    if (local124 == 0)
                goto INSN_181BAD83F
            endif

		    if (local124 == 0)
                goto INSN_181BB037F
            endif

		    INSN_181BAD83F:
		    local120[3] = local124

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local120) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_181BAD89A:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_181BAD8AE
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_181BAD8B2
            endif

		    INSN_181BAD8AE:

		    INSN_181BAD8B2:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_181BAD8C5
            endif

		    if (local36 <= 10)
                goto INSN_181BAD8C8
            endif

		    INSN_181BAD8C5:
		    ulong local132 = 0

		    INSN_181BAD8C8:
		    ulong local133 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local132, local133, 10, local134) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_181BAD905:

		    if ( == 0)
                goto INSN_181BAD953
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_181BAD953:

		    if ( == 0)
                goto INSN_181BAD968
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_181BAD968:

		    if ( == 0)
                goto INSN_181BAD97D
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_181BAD97D:

		    if ( == 0)
                goto INSN_181BAD994
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_181BAD994:

		    if ( == 0)
                goto INSN_181BAD9AB
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_181BAD9AB:

		    if ( == 0)
                goto INSN_181BAD9C2
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_181BAD9C2:
		endif
        

		if ( == 0)
            goto INSN_181BADAD7
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_181BADAD7
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_181BADAD7:

		if (item == 0)
            goto INSN_181BADC4F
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
            goto INSN_181BADB8D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_181BADB8D:

		if (length3 == 0)
            goto INSN_181BADBD9
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_181BADBD9:

		if (length3 == 0)
            goto INSN_181BADC2B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_181BADC2B:

		if (length3 == 0)
            goto INSN_181BADC4F
        endif
		ulong local178 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_181BADC4F:
		ulong local181 = 0

		if ( == 0)
            goto INSN_181BAE462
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
            goto INSN_181BAE097
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_181BADE97
        endif
		System.Object[] local191 = new System.Object[4]

		if (local191 == 0)
            goto INSN_181BADD3C
        endif

		if (local191 == 0)
            goto INSN_181BB03A5
        endif

		INSN_181BADD3C:
		local191[0] = local191
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_181BADD90
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_181BB03C5
        endif

		INSN_181BADD90:
		local191[1] = aiMove_Shared_NextWaypoint2

		if (local194 == 0)
            goto INSN_181BADDDF
        endif

		if (local194 == 0)
            goto INSN_181BB03E5
        endif

		INSN_181BADDDF:
		local191[2] = local194

		if (local196 == 0)
            goto INSN_181BADE32
        endif

		if (local196 == 0)
            goto INSN_181BB0405
        endif

		INSN_181BADE32:
		local191[3] = local196

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local191) //(String format, Object[] args)

		INSN_181BADE97:
		ulong local199 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local199, local196, local196) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		if (int324 <= local196)
            goto INSN_181BAE078
        endif
		System.Object[] local202 = new System.Object[4]

		if (local202 == 0)
            goto INSN_181BADF1D
        endif

		if (local202 == 0)
            goto INSN_181BB0425
        endif

		INSN_181BADF1D:
		local202[0] = local202
		System.Int32 int325 = this.AiMove_Shared_NextWaypoint.y

		if (int325 == 0)
            goto INSN_181BADF71
        endif

		if (int325 == 0)
            goto INSN_181BB0445
        endif

		INSN_181BADF71:
		local202[1] = int325

		if (local205 == 0)
            goto INSN_181BADFC0
        endif

		if (local205 == 0)
            goto INSN_181BB0465
        endif

		INSN_181BADFC0:
		local202[2] = local205

		if (local207 == 0)
            goto INSN_181BAE013
        endif

		if (local207 == 0)
            goto INSN_181BB0485
        endif

		INSN_181BAE013:
		local202[3] = local207

		System.String string5 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local202) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Int32 int326 = this.AiMove_Shared_NextWaypoint.y

		INSN_181BAE078:
		ulong local212 = 0

		System.Int32 int327 = netBuffer.WriteRangedInteger(local212, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_181BAE097:

		if (length3 == 0)
            goto INSN_181BAE462
        endif
		Unity.Mathematics.int2 aiMove_Shared_Waypoint = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint <= 0x3200)
            goto INSN_181BAE262
        endif
		System.Object[] local215 = new System.Object[4]

		if (local215 == 0)
            goto INSN_181BAE107
        endif

		if (local215 == 0)
            goto INSN_181BB04A5
        endif

		INSN_181BAE107:
		local215[0] = local215
		Unity.Mathematics.int2 aiMove_Shared_Waypoint2 = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_181BAE15B
        endif

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_181BB04D1
        endif

		INSN_181BAE15B:
		local215[1] = aiMove_Shared_Waypoint2

		if (local218 == 0)
            goto INSN_181BAE1AA
        endif

		if (local218 == 0)
            goto INSN_181BB04F1
        endif

		INSN_181BAE1AA:
		local215[2] = local218

		if (local220 == 0)
            goto INSN_181BAE1FD
        endif

		if (local220 == 0)
            goto INSN_181BB0511
        endif

		INSN_181BAE1FD:
		local215[3] = local220

		System.String string6 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local215) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string6) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_Waypoint3 = this.AiMove_Shared_Waypoint

		INSN_181BAE262:
		ulong local225 = 0

		System.Int32 int328 = netBuffer.WriteRangedInteger(local225, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int329 = this.AiMove_Shared_Waypoint.y

		if (int329 <= 0x3200)
            goto INSN_181BAE443
        endif
		System.Object[] local228 = new System.Object[4]

		if (local228 == 0)
            goto INSN_181BAE2E8
        endif

		if (local228 == 0)
            goto INSN_181BB0531
        endif

		INSN_181BAE2E8:
		local228[0] = local228
		System.Int32 int3210 = this.AiMove_Shared_Waypoint.y

		if (int3210 == 0)
            goto INSN_181BAE33C
        endif

		if (int3210 == 0)
            goto INSN_181BB0551
        endif

		INSN_181BAE33C:
		local228[1] = int3210

		if (local231 == 0)
            goto INSN_181BAE38B
        endif

		if (local231 == 0)
            goto INSN_181BB0571
        endif

		INSN_181BAE38B:
		local228[2] = local231

		if (local233 == 0)
            goto INSN_181BAE3DE
        endif

		if (local233 == 0)
            goto INSN_181BB0591
        endif

		INSN_181BAE3DE:
		local228[3] = local233

		System.String string7 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local228) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string7) //(Object message)
		System.Int32 int3211 = this.AiMove_Shared_Waypoint.y

		INSN_181BAE443:
		ulong local238 = 0

		System.Int32 int3212 = netBuffer.WriteRangedInteger(local238, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_181BAE462:

		if ( == 0)
            goto INSN_181BAE725
        endif
		System.Int32 48 = 48

		[instruction error - managed method being called is null]
		System.Int32 50 = 50

		[instruction error - managed method being called is null]
		length3 = int3212

		netBuffer.Write(int3212) //(Boolean value)
		int3212 = length3

		netBuffer.Write(int3212) //(Boolean value)

		if (int3212 == 0)
            goto INSN_181BAE6FD
        endif
		System.Single bloodConsumeSource_BloodQuality = this.BloodConsumeSource_BloodQuality

		if (local36 > bloodConsumeSource_BloodQuality)
            goto INSN_181BAE4E4
        endif

		if (bloodConsumeSource_BloodQuality <= 100)
            goto INSN_181BAE692
        endif

		INSN_181BAE4E4:
		System.Object[] local245 = new System.Object[4]

		if (local245 == 0)
            goto INSN_181BAE538
        endif

		if (local245 == 0)
            goto INSN_181BB05B1
        endif

		INSN_181BAE538:
		local245[0] = local245
		System.Single bloodConsumeSource_BloodQuality2 = this.BloodConsumeSource_BloodQuality

		if (local245 == 0)
            goto INSN_181BAE590
        endif

		if (local245 == 0)
            goto INSN_181BB05DD
        endif

		INSN_181BAE590:
		local245[1] = local245

		if (local249 == 0)
            goto INSN_181BAE5E2
        endif

		if (local249 == 0)
            goto INSN_181BB05FD
        endif

		INSN_181BAE5E2:
		local245[2] = local249

		if (local249 == 0)
            goto INSN_181BAE634
        endif

		if (local249 == 0)
            goto INSN_181BB061D
        endif

		INSN_181BAE634:
		local245[3] = local249

		System.String string8 = System.String.Format("Synced Float '(float)BloodConsumeSource_BloodQuality' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local245) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string8) //(Object message)
		System.Single bloodConsumeSource_BloodQuality3 = this.BloodConsumeSource_BloodQuality

		INSN_181BAE692:
		bloodConsumeSource_BloodQuality2 = bloodConsumeSource_BloodQuality3

		[instruction error - managed method being called is null]

		if (string8 != 0)
            goto INSN_181BAE6A6
        endif

		if (bloodConsumeSource_BloodQuality3 <= 100)
            goto INSN_181BAE6AA
        endif

		INSN_181BAE6A6:

		INSN_181BAE6AA:

		[instruction error - managed method being called is null]

		if (string8 != 0)
            goto INSN_181BAE6BD
        endif

		if (local36 <= 100)
            goto INSN_181BAE6C0
        endif

		INSN_181BAE6BD:

		INSN_181BAE6C0:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local36, local36, 100, local257) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_181BAE6FD:
		System.Boolean bloodConsumeSource_CanBeConsumed = this.BloodConsumeSource_CanBeConsumed

		netBuffer.Write(bloodConsumeSource_CanBeConsumed) //(Boolean value)

		if (length3 == 0)
            goto INSN_181BAE725
        endif

		netBuffer.Write()

		INSN_181BAE725:

		if ( == 0)
            goto INSN_181BAE78B
        endif
		System.Int32 51 = 51

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string8 == 0)
            goto INSN_181BAE78B
        endif

		netBuffer.Write()
		System.Single single = this.DeathRagdollForce_Force.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.DeathRagdollForce_Force.z

		netBuffer.Write(single2) //(Single source)

		INSN_181BAE78B:

		if ( == 0)
            goto INSN_181BAE97B
        endif
		System.Int32 52 = 52

		[instruction error - managed method being called is null]
		System.Int32 53 = 53

		[instruction error - managed method being called is null]
		System.Int32 54 = 54

		[instruction error - managed method being called is null]
		System.Int32 55 = 55

		[instruction error - managed method being called is null]
		System.Int32 56 = 56

		[instruction error - managed method being called is null]
		System.Int32 57 = 57

		[instruction error - managed method being called is null]
		System.Int32 58 = 58

		[instruction error - managed method being called is null]
		System.Int32 59 = 59

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string8 == 0)
            goto INSN_181BAE8CD
        endif
		System.Single _Value6 = this.DynamicCollision_AgainstPlayers_HardnessThreshold._Value

		netBuffer.Write(_Value6) //(Single source)

		INSN_181BAE8CD:

		if (string8 == 0)
            goto INSN_181BAE8E5
        endif
		System.Single _Value7 = this.DynamicCollision_AgainstPlayers_PushStrengthMax._Value

		netBuffer.Write(_Value7) //(Single source)

		INSN_181BAE8E5:

		if (string8 == 0)
            goto INSN_181BAE8FD
        endif
		System.Single _Value8 = this.DynamicCollision_AgainstPlayers_PushStrengthMin._Value

		netBuffer.Write(_Value8) //(Single source)

		INSN_181BAE8FD:

		if (string8 == 0)
            goto INSN_181BAE915
        endif
		System.Single _Value9 = this.DynamicCollision_AgainstUnits_HardnessThreshold._Value

		netBuffer.Write(_Value9) //(Single source)

		INSN_181BAE915:

		if ( == 0)
            goto INSN_181BAE92E
        endif
		System.Single _Value10 = this.DynamicCollision_AgainstUnits_PushStrengthMax._Value

		netBuffer.Write(_Value10) //(Single source)

		INSN_181BAE92E:

		if ( == 0)
            goto INSN_181BAE948
        endif
		System.Single _Value11 = this.DynamicCollision_AgainstUnits_PushStrengthMin._Value

		netBuffer.Write(_Value11) //(Single source)

		INSN_181BAE948:

		if ( == 0)
            goto INSN_181BAE962
        endif
		System.Single dynamicCollision_AgainstUnits_RadiusVariation = this.DynamicCollision_AgainstUnits_RadiusVariation

		netBuffer.Write(dynamicCollision_AgainstUnits_RadiusVariation) //(Single source)

		INSN_181BAE962:

		if ( == 0)
            goto INSN_181BAE97B
        endif
		System.Boolean _Value12 = this.DynamicCollision_IsActive._Value

		netBuffer.Write(_Value12) //(Boolean value)

		INSN_181BAE97B:

		if ( == 0)
            goto INSN_181BAE9B9
        endif
		System.Int32 60 = 60

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string8 == 0)
            goto INSN_181BAE9B9
        endif

		netBuffer.Write()

		INSN_181BAE9B9:

		if ( == 0)
            goto INSN_181BAEF16
        endif
		System.Int32 62 = 62

		[instruction error - managed method being called is null]
		System.Int32 63 = 63

		[instruction error - managed method being called is null]
		System.Int32 64 = 64

		[instruction error - managed method being called is null]
		System.Int32 65 = 65

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (string8 == 0)
            goto INSN_181BAEA7B
        endif
		System.Single _Value13 = this.Health_MaxHealth._Value

		netBuffer.Write(_Value13) //(Single source)

		INSN_181BAEA7B:

		if (string8 == 0)
            goto INSN_181BAECC1
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local36 > health_MaxRecoveryHealth)
            goto INSN_181BAEAA4
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_181BAEC52
        endif

		INSN_181BAEAA4:
		System.Object[] local319 = new System.Object[4]

		if (local319 == 0)
            goto INSN_181BAEAF8
        endif

		if (local319 == 0)
            goto INSN_181BB063D
        endif

		INSN_181BAEAF8:
		local319[0] = local319
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local319 == 0)
            goto INSN_181BAEB50
        endif

		if (local319 == 0)
            goto INSN_181BB0663
        endif

		INSN_181BAEB50:
		local319[1] = local319

		if (local323 == 0)
            goto INSN_181BAEBA2
        endif

		if (local323 == 0)
            goto INSN_181BB0683
        endif

		INSN_181BAEBA2:
		local319[2] = local323

		if (local323 == 0)
            goto INSN_181BAEBF4
        endif

		if (local323 == 0)
            goto INSN_181BB06A3
        endif

		INSN_181BAEBF4:
		local319[3] = local323

		System.String string9 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local319) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string9) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_181BAEC52:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string9 != 0)
            goto INSN_181BAEC66
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_181BAEC6A
        endif

		INSN_181BAEC66:

		INSN_181BAEC6A:

		[instruction error - managed method being called is null]

		if (string9 != 0)
            goto INSN_181BAEC7D
        endif

		if (local36 <= 100000)
            goto INSN_181BAEC80
        endif

		INSN_181BAEC7D:

		INSN_181BAEC80:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local36, local36, 100000, local332) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_181BAECC1:

		if (string8 == 0)
            goto INSN_181BAECD9
        endif

		netBuffer.Write(local36) //(Double source)

		INSN_181BAECD9:

		if (string8 == 0)
            goto INSN_181BAEF16
        endif
		System.Single health_Value = this.Health_Value

		if (local36 > health_Value)
            goto INSN_181BAECF9
        endif

		if (health_Value <= 100000)
            goto INSN_181BAEEA7
        endif

		INSN_181BAECF9:
		System.Object[] local335 = new System.Object[4]

		if (local335 == 0)
            goto INSN_181BAED4D
        endif

		if (local335 == 0)
            goto INSN_181BB06C3
        endif

		INSN_181BAED4D:
		local335[0] = local335
		System.Single health_Value2 = this.Health_Value

		if (local335 == 0)
            goto INSN_181BAEDA5
        endif

		if (local335 == 0)
            goto INSN_181BB06E9
        endif

		INSN_181BAEDA5:
		local335[1] = local335

		if (local339 == 0)
            goto INSN_181BAEDF7
        endif

		if (local339 == 0)
            goto INSN_181BB0709
        endif

		INSN_181BAEDF7:
		local335[2] = local339

		if (local339 == 0)
            goto INSN_181BAEE49
        endif

		if (local339 == 0)
            goto INSN_181BB0729
        endif

		INSN_181BAEE49:
		local335[3] = local339

		System.String string10 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local335) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string10) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_181BAEEA7:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string10 != 0)
            goto INSN_181BAEEBB
        endif

		if (health_Value3 <= 100000)
            goto INSN_181BAEEBF
        endif

		INSN_181BAEEBB:

		INSN_181BAEEBF:

		[instruction error - managed method being called is null]

		if (string10 != 0)
            goto INSN_181BAEED2
        endif

		if (local36 <= 100000)
            goto INSN_181BAEED5
        endif

		INSN_181BAEED2:

		INSN_181BAEED5:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local36, local36, 100000, local348) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_181BAEF16:

		if ( == 0)
            goto INSN_181BAEF55
        endif
		System.Int32 66 = 66

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_181BAEF55
        endif
		System.Boolean _Value14 = this.Height_DisableCorrection._Value

		netBuffer.Write(_Value14) //(Boolean value)

		INSN_181BAEF55:

		if ( == 0)
            goto INSN_181BAEF94
        endif
		System.Int32 67 = 67

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_181BAEF94
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_181BAEF94:

		if ( == 0)
            goto INSN_181BAEFAD
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_181BAEFAD:

		if ( == 0)
            goto INSN_181BAEFEC
        endif
		System.Int32 69 = 69

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_181BAEFEC
        endif
		System.Boolean _Value15 = this.IsSpellControlled_Value._Value

		netBuffer.Write(_Value15) //(Boolean value)

		INSN_181BAEFEC:

		if ( == 0)
            goto INSN_181BAF25E
        endif
		System.Int32 70 = 70

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_181BAF25E
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local36 > lifeTime_Duration)
            goto INSN_181BAF041
        endif

		if (lifeTime_Duration <= 0x461C4000)
            goto INSN_181BAF1EF
        endif

		INSN_181BAF041:
		System.Object[] local366 = new System.Object[4]

		if (local366 == 0)
            goto INSN_181BAF095
        endif

		if (local366 == 0)
            goto INSN_181BB0749
        endif

		INSN_181BAF095:
		local366[0] = local366
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		if (local366 == 0)
            goto INSN_181BAF0ED
        endif

		if (local366 == 0)
            goto INSN_181BB076F
        endif

		INSN_181BAF0ED:
		local366[1] = local366

		if (local370 == 0)
            goto INSN_181BAF13F
        endif

		if (local370 == 0)
            goto INSN_181BB078F
        endif

		INSN_181BAF13F:
		local366[2] = local370

		if (local370 == 0)
            goto INSN_181BAF191
        endif

		if (local370 == 0)
            goto INSN_181BB07AF
        endif

		INSN_181BAF191:
		local366[3] = local370

		System.String string11 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local366) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string11) //(Object message)
		System.Single lifeTime_Duration3 = this.LifeTime_Duration

		INSN_181BAF1EF:
		lifeTime_Duration2 = lifeTime_Duration3

		[instruction error - managed method being called is null]

		if (string11 != 0)
            goto INSN_181BAF203
        endif

		if (lifeTime_Duration3 <= 0x461C4000)
            goto INSN_181BAF207
        endif

		INSN_181BAF203:

		INSN_181BAF207:

		[instruction error - managed method being called is null]

		if (string11 != 0)
            goto INSN_181BAF21A
        endif

		if (local36 <= 0x461C4000)
            goto INSN_181BAF21D
        endif

		INSN_181BAF21A:

		INSN_181BAF21D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acbgdcddbgg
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
                goto INSN_181BAB928
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_181BAB928:

		    if (boolean3 == False)
                goto INSN_181BAB989
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local77 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_181BAB989:
		    ulong local78 = 0

		    if (boolean4 == False)
                goto INSN_181BAB9A1
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_181BAB9A1:

		    if ( == 0)
                goto INSN_181BAB9EC
            endif
		    ulong local81 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local81, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_181BAB9EC:

		    if ( == 0)
                goto INSN_181BABA1C
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_181BABA1C:

		    if ( == 0)
                goto INSN_181BABA5F
            endif
		    ulong local88 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local88, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_181BABA5F:

		    if ( == 0)
                goto INSN_181BABA73
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_181BABA73:

		    if ( == 0)
                goto INSN_181BABAA2
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_181BABAA2:

		    if ( == 0)
                goto INSN_181BABAE5
            endif
		    ulong local95 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local95, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_181BABAE5:

		    if ( == 0)
                goto INSN_181BABB42
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_181BABB42:

		    if ( == 0)
                goto INSN_181BABB56
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_181BABB56:

		    if ( == 0)
                goto INSN_181BABB6A
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_181BABB6A:

		    if ( == 0)
                goto INSN_181BABB9A
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_181BABB9A:

		    if ( == 0)
                goto INSN_181BABBCA
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_181BABBCA:

		    if ( == 0)
                goto INSN_181BABBFA
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_181BABBFA:
		endif
        

		if ( == 0)
            goto INSN_181BABD04
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_181BABD04
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local129 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local129) //(T elem)
		local5 += 1

		INSN_181BABD04:

		if ( == 0)
            goto INSN_181BABE3D
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_181BABD5D
        endif
		ulong local141 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local141, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_181BABD5D:

		if (boolean20 == False)
            goto INSN_181BABDBD
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_181BABDBD:

		if (boolean21 == False)
            goto INSN_181BABE20
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_181BABE20:

		if (boolean22 == False)
            goto INSN_181BABE3D
        endif
		ulong local154 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local154, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_181BABE3D:

		if ( == 0)
            goto INSN_181BABEF4
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_181BABEBB
        endif
		ulong local165 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local165, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local168 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local168, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_181BABEBB:

		if (boolean24 == False)
            goto INSN_181BABEF4
        endif
		ulong local171 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local171, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local174 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local174, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_181BABEF4:

		if ( == 0)
            goto INSN_181BABF8F
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		if (boolean23 == False)
            goto INSN_181BABF68
        endif
		ulong local181 = 0

		System.Single single8 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local181, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.BloodConsumeSource_BloodQuality = single8

		INSN_181BABF68:

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		this.BloodConsumeSource_CanBeConsumed = boolean29

		if (boolean24 == False)
            goto INSN_181BABF8F
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()
		this.BloodConsumeSource_UnitBloodType = int3213

		INSN_181BABF8F:

		if ( == 0)
            goto INSN_181BABFDC
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		if (boolean30 == False)
            goto INSN_181BABFDC
        endif

		System.Single single9 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single10

		System.Single single11 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single11

		INSN_181BABFDC:

		if ( == 0)
            goto INSN_181BAC1C9
        endif

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean23 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		boolean24 = boolean32

		System.Boolean boolean33 = netBuffer.ReadBoolean()
		boolean21 = boolean33

		System.Boolean boolean34 = netBuffer.ReadBoolean()
		boolean22 = boolean34

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_181BAC084
        endif

		System.Single single12 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_181BAC084:

		if (boolean24 == False)
            goto INSN_181BAC0B9
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single12 = single13

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_181BAC0B9:

		if (boolean21 == False)
            goto INSN_181BAC0EE
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single12 = single14

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_181BAC0EE:

		if (boolean22 == False)
            goto INSN_181BAC123
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single12 = single15

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_181BAC123:

		if ( == 0)
            goto INSN_181BAC159
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single12 = single16

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_181BAC159:

		if ( == 0)
            goto INSN_181BAC18F
        endif

		System.Single single17 = netBuffer.ReadFloat()
		single12 = single17

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single17) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_181BAC18F:

		if ( == 0)
            goto INSN_181BAC1A8
        endif

		System.Single single18 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single18

		INSN_181BAC1A8:

		if ( == 0)
            goto INSN_181BAC1C9
        endif

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean39) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_181BAC1C9:

		if ( == 0)
            goto INSN_181BAC20C
        endif

		System.Boolean boolean40 = netBuffer.ReadBoolean()

		if (boolean40 == False)
            goto INSN_181BAC20C
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.FactionReference_FactionGuid._Identifier = int3214

		INSN_181BAC20C:

		if ( == 0)
            goto INSN_181BAC343
        endif

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		boolean23 = boolean41

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		boolean24 = boolean42

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean21 = boolean43

		System.Boolean boolean44 = netBuffer.ReadBoolean()
		boolean22 = boolean44

		System.Boolean boolean45 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean45

		if (boolean23 == False)
            goto INSN_181BAC291
        endif

		System.Single single19 = netBuffer.ReadFloat()
		single12 = single19

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_181BAC291:

		if (boolean24 == False)
            goto INSN_181BAC2E2
        endif
		ulong local268 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local268, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single20

		INSN_181BAC2E2:

		if (boolean21 == False)
            goto INSN_181BAC2FA
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_181BAC2FA:

		if (boolean22 == False)
            goto INSN_181BAC343
        endif
		ulong local273 = 0

		System.Single single21 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local273, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single21

		INSN_181BAC343:

		if ( == 0)
            goto INSN_181BAC37A
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		if (boolean46 == False)
            goto INSN_181BAC37A
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean47) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_181BAC37A:

		if ( == 0)
            goto INSN_181BAC39F
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		if (boolean48 == False)
            goto INSN_181BAC39F
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_181BAC39F:

		if ( == 0)
            goto INSN_181BAC3B6
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean49

		INSN_181BAC3B6:

		if ( == 0)
            goto INSN_181BAC3E5
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		if (boolean50 == False)
            goto INSN_181BAC3E5
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_181BAC3E5:

		if ( == 0)
            goto INSN_181BAC442
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()

		if (boolean52 == False)
            goto INSN_181BAC442
        endif
		ulong local295 = 0

		System.Single single22 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local295, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single22

		INSN_181BAC442:

		if ( == 0)
            goto INSN_181BAC4A1
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean23 = boolean53

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean24 = boolean54

		if (boolean23 == False)
            goto INSN_181BAC481
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_181BAC481:

		if (boolean24 == False)
            goto INSN_181BAC4A1
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean56) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_181BAC4A1:

		if ( == 0)
            goto INSN_181BAC515
        endif

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean23 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()
		boolean24 = boolean58

		if (boolean23 == False)
            goto INSN_181BAC4E0
        endif

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean59) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_181BAC4E0:

		if (boolean24 == False)
            goto INSN_181BAC515
        endif

		System.Single single23 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single23) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_181BAC515:

		if ( == 0)
            goto INSN_181BAC6D3
        endif

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		boolean23 = boolean60

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		boolean24 = boolean61

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		boolean21 = boolean62

		System.Boolean boolean63 = netBuffer.ReadBoolean()
		boolean22 = boolean63

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		System.Boolean boolean65 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_181BAC586
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_181BAC586:

		if (boolean24 == False)
            goto INSN_181BAC5DB
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single23

		INSN_181BAC5DB:

		if (boolean21 == False)
            goto INSN_181BAC629
        endif
		ulong local339 = 0

		System.Single single24 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local339, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single24

		INSN_181BAC629:

		if (boolean22 == False)
            goto INSN_181BAC654
        endif

		System.Single single25 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single25

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single26

		INSN_181BAC654:

		if ( == 0)
            goto INSN_181BAC696
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant225

		INSN_181BAC696:

		if ( == 0)
            goto INSN_181BAC6C2
        endif

		System.Single single27 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single27

		System.Single single28 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single28

		INSN_181BAC6C2:

		System.Boolean boolean66 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean66

		INSN_181BAC6D3:

		if ( == 0)
            goto INSN_181BAC778
        endif

		System.Boolean boolean67 = netBuffer.ReadBoolean()
		boolean23 = boolean67

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean24 = boolean68

		System.Boolean boolean69 = netBuffer.ReadBoolean()
		boolean21 = boolean69

		if (boolean23 == False)
            goto INSN_181BAC724
        endif

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean70) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_181BAC724:

		if (boolean24 == False)
            goto INSN_181BAC744
        endif

		System.Boolean boolean71 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean71) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_181BAC744:

		if (boolean21 == False)
            goto INSN_181BAC778
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.Stealthable_StealthBushId._Identifier = int3215

		INSN_181BAC778:

		if ( == 0)
            goto INSN_181BAC928
        endif

		System.Boolean boolean72 = netBuffer.ReadBoolean()
		boolean23 = boolean72

		System.Boolean boolean73 = netBuffer.ReadBoolean()
		boolean24 = boolean73

		System.Boolean boolean74 = netBuffer.ReadBoolean()
		boolean21 = boolean74

		System.Boolean boolean75 = netBuffer.ReadBoolean()
		boolean22 = boolean75

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_181BAC826
        endif
		ulong local384 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local384) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single28
		this.TargetDirection_AimDirection.z = local339

		INSN_181BAC826:

		if (boolean24 == False)
            goto INSN_181BAC846
        endif

		System.Boolean boolean78 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean78) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_181BAC846:

		if (boolean21 == False)
            goto INSN_181BAC891
        endif
		ulong local390 = 0
		ulong local391 = 0

		System.Single single29 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local391, 5000, local390) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single29

		INSN_181BAC891:

		if (boolean22 == False)
            goto INSN_181BAC8E6
        endif

		INSN_181BAC8E6:

		if ( == 0)
            goto INSN_181BAC907
        endif

		System.Boolean boolean79 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean79) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_181BAC907:

		if ( == 0)
            goto INSN_181BAC928
        endif

		System.Boolean boolean80 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean80) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_181BAC928:

		if ( == 0)
            goto INSN_181BAC9AA
        endif

		System.Boolean boolean81 = netBuffer.ReadBoolean()

		if (boolean81 == False)
            goto INSN_181BAC9AA
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'21' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_181BAC9AA:

		if ( == 0)
            goto INSN_181BAC9E0
        endif

		System.Boolean boolean82 = netBuffer.ReadBoolean()

		if (boolean82 == False)
            goto INSN_181BAC9E0
        endif
		ulong local414 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local414, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3216

		INSN_181BAC9E0:

		if ( == 0)
            goto INSN_181BACA38
        endif

		System.Boolean boolean83 = netBuffer.ReadBoolean()

		if (boolean83 == False)
            goto INSN_181BACA38
        endif
		ulong local419 = 0

		System.Single single30 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local419, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Torture_TortureModifier = single30

		INSN_181BACA38:

		if ( == 0)
            goto INSN_181BACA6E
        endif

		System.Boolean boolean84 = netBuffer.ReadBoolean()

		if (boolean84 == False)
            goto INSN_181BACA6E
        endif
		ulong local424 = 0

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local424, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int3217

		INSN_181BACA6E:

		if ( == 0)
            goto INSN_181BACAE2
        endif

		System.Boolean boolean85 = netBuffer.ReadBoolean()

		System.Boolean boolean86 = netBuffer.ReadBoolean()

		if (boolean85 == False)
            goto INSN_181BACAAD
        endif

		System.Boolean boolean87 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool13 = ProjectM.ModifiableBool.ForceSet(boolean87) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool13

		INSN_181BACAAD:

		if (boolean86 == False)
            goto INSN_181BACAE2
        endif

		System.Single single31 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.ForceSet(single31) //(Single value)
		System.UInt16 _Identifier13 = modifiableFloat13._Identifier
		this.Vision_Range._Identifier = _Identifier13

		INSN_181BACAE2:
		return


