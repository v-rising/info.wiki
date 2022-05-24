Type: Snapshot_ddgcjciic


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ddgcjciic
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 87 = 87
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 20) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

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
		ulong local32 = 0

		if (item != 0)
		    System.Int32 20 = 20

		    [instruction error - managed method being called is null]
		    System.Int32 21 = 21

		    [instruction error - managed method being called is null]
		    System.Int32 22 = 22

		    [instruction error - managed method being called is null]
		    System.Int32 23 = 23

		    [instruction error - managed method being called is null]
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
                goto INSN_184FBE9A7
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184FBE9A7:

		    if (item == 0)
                goto INSN_184FBE9F3
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184FBE9F3:

		    if (item == 0)
                goto INSN_184FBEA08
            endif

		    netBuffer.Write()

		    INSN_184FBEA08:

		    if ( == 0)
                goto INSN_184FBEC47
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local32 > abilityBar_Shared_CastTime)
                goto INSN_184FBEA2F
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_184FBEBD7
            endif

		    INSN_184FBEA2F:
		    System.Object[] local76 = new System.Object[4]

		    if (local76 == 0)
                goto INSN_184FBEA83
            endif

		    if (local76 == 0)
                goto INSN_184FC125D
            endif

		    INSN_184FBEA83:
		    local76[0] = local76
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local76 == 0)
                goto INSN_184FBEAD8
            endif

		    if (local76 == 0)
                goto INSN_184FC127D
            endif

		    INSN_184FBEAD8:
		    local76[1] = local76

		    if (local80 == 0)
                goto INSN_184FBEB2A
            endif

		    if (local80 == 0)
                goto INSN_184FC129D
            endif

		    INSN_184FBEB2A:
		    local76[2] = local80

		    if (local80 == 0)
                goto INSN_184FBEB7C
            endif

		    if (local80 == 0)
                goto INSN_184FC12BD
            endif

		    INSN_184FBEB7C:
		    local76[3] = local80

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local76) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_184FBEBD7:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184FBEBEB
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_184FBEBEF
            endif

		    INSN_184FBEBEB:

		    INSN_184FBEBEF:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184FBEC02
            endif

		    if (local32 <= 10)
                goto INSN_184FBEC05
            endif

		    INSN_184FBEC02:
		    ulong local88 = 0

		    INSN_184FBEC05:
		    ulong local89 = 0
		    ulong local90 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local88, local90, 10, local91) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184FBEC47:
		    ulong local92 = 0

		    if ( == 0)
                goto INSN_184FBEC61
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_184FBEC61:

		    if ( == 0)
                goto INSN_184FBEE93
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local32 > abilityBar_Shared_GlobalCooldown)
                goto INSN_184FBEC80
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_184FBEE28
            endif

		    INSN_184FBEC80:
		    System.Object[] local96 = new System.Object[4]

		    if (local96 == 0)
                goto INSN_184FBECD4
            endif

		    if (local96 == 0)
                goto INSN_184FC12E3
            endif

		    INSN_184FBECD4:
		    local96[0] = local96
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local96 == 0)
                goto INSN_184FBED29
            endif

		    if (local96 == 0)
                goto INSN_184FC1303
            endif

		    INSN_184FBED29:
		    local96[1] = local96

		    if (local100 == 0)
                goto INSN_184FBED7B
            endif

		    if (local100 == 0)
                goto INSN_184FC1323
            endif

		    INSN_184FBED7B:
		    local96[2] = local100

		    if (local100 == 0)
                goto INSN_184FBEDCD
            endif

		    if (local100 == 0)
                goto INSN_184FC1343
            endif

		    INSN_184FBEDCD:
		    local96[3] = local100

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local96) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_184FBEE28:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184FBEE3C
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_184FBEE40
            endif

		    INSN_184FBEE3C:

		    INSN_184FBEE40:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184FBEE53
            endif

		    if (local32 <= 10)
                goto INSN_184FBEE56
            endif

		    INSN_184FBEE53:
		    ulong local108 = 0

		    INSN_184FBEE56:
		    ulong local109 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local108, local109, 10, local110) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184FBEE93:

		    if ( == 0)
                goto INSN_184FBEEA8
            endif

		    netBuffer.Write()

		    INSN_184FBEEA8:

		    if ( == 0)
                goto INSN_184FBEEBD
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_184FBEEBD:

		    if ( == 0)
                goto INSN_184FBF0EF
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local32 > abilityBar_Shared_PostCastTime)
                goto INSN_184FBEEDC
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_184FBF084
            endif

		    INSN_184FBEEDC:
		    System.Object[] local116 = new System.Object[4]

		    if (local116 == 0)
                goto INSN_184FBEF30
            endif

		    if (local116 == 0)
                goto INSN_184FC1363
            endif

		    INSN_184FBEF30:
		    local116[0] = local116
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local116 == 0)
                goto INSN_184FBEF85
            endif

		    if (local116 == 0)
                goto INSN_184FC1389
            endif

		    INSN_184FBEF85:
		    local116[1] = local116

		    if (local120 == 0)
                goto INSN_184FBEFD7
            endif

		    if (local120 == 0)
                goto INSN_184FC13A9
            endif

		    INSN_184FBEFD7:
		    local116[2] = local120

		    if (local120 == 0)
                goto INSN_184FBF029
            endif

		    if (local120 == 0)
                goto INSN_184FC13C9
            endif

		    INSN_184FBF029:
		    local116[3] = local120

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local116) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_184FBF084:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184FBF098
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_184FBF09C
            endif

		    INSN_184FBF098:

		    INSN_184FBF09C:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184FBF0AF
            endif

		    if (local32 <= 10)
                goto INSN_184FBF0B2
            endif

		    INSN_184FBF0AF:
		    ulong local128 = 0

		    INSN_184FBF0B2:
		    ulong local129 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local128, local129, 10, local130) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184FBF0EF:

		    if ( == 0)
                goto INSN_184FBF13D
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184FBF13D:

		    if ( == 0)
                goto INSN_184FBF152
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_184FBF152:

		    if ( == 0)
                goto INSN_184FBF167
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_184FBF167:

		    if ( == 0)
                goto INSN_184FBF17E
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_184FBF17E:

		    if ( == 0)
                goto INSN_184FBF195
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_184FBF195:

		    if ( == 0)
                goto INSN_184FBF1AC
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_184FBF1AC:
		endif
        

		if ( == 0)
            goto INSN_184FBF2B7
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184FBF2B7
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_184FBF2B7:

		if (item == 0)
            goto INSN_184FBF42F
        endif
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		System.Int32 38 = 38

		[instruction error - managed method being called is null]
		System.Int32 39 = 39

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_184FBF36D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_184FBF36D:

		if (length3 == 0)
            goto INSN_184FBF3B9
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184FBF3B9:

		if (length3 == 0)
            goto INSN_184FBF40B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_184FBF40B:

		if (length3 == 0)
            goto INSN_184FBF42F
        endif
		ulong local174 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_184FBF42F:
		ulong local177 = 0

		if ( == 0)
            goto INSN_184FBFC41
        endif
		System.Int32 42 = 42

		[instruction error - managed method being called is null]
		System.Int32 43 = 43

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
            goto INSN_184FBF876
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_184FBF676
        endif
		System.Object[] local187 = new System.Object[4]

		if (local187 == 0)
            goto INSN_184FBF51B
        endif

		if (local187 == 0)
            goto INSN_184FC13EF
        endif

		INSN_184FBF51B:
		local187[0] = local187
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184FBF56F
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184FC140F
        endif

		INSN_184FBF56F:
		local187[1] = aiMove_Shared_NextWaypoint2

		if (local190 == 0)
            goto INSN_184FBF5BE
        endif

		if (local190 == 0)
            goto INSN_184FC142F
        endif

		INSN_184FBF5BE:
		local187[2] = local190

		if (local192 == 0)
            goto INSN_184FBF611
        endif

		if (local192 == 0)
            goto INSN_184FC144F
        endif

		INSN_184FBF611:
		local187[3] = local192

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local187) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_184FBF676:
		ulong local197 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local197, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		if (int324 <= 0x3200)
            goto INSN_184FBF857
        endif
		System.Object[] local200 = new System.Object[4]

		if (local200 == 0)
            goto INSN_184FBF6FC
        endif

		INSN_184FBF6FC:
		local200[0] = local200
		System.Int32 int325 = this.AiMove_Shared_NextWaypoint.y

		if (int325 == 0)
            goto INSN_184FBF750
        endif

		if (int325 == 0)
            goto INSN_184FC148F
        endif

		INSN_184FBF750:
		local200[1] = int325

		if (local203 == 0)
            goto INSN_184FBF79F
        endif

		if (local203 == 0)
            goto INSN_184FC14AF
        endif

		INSN_184FBF79F:
		local200[2] = local203

		if (local205 == 0)
            goto INSN_184FBF7F2
        endif

		if (local205 == 0)
            goto INSN_184FC14CF
        endif

		INSN_184FBF7F2:
		local200[3] = local205

		System.String string5 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local200) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Int32 int326 = this.AiMove_Shared_NextWaypoint.y

		INSN_184FBF857:
		ulong local210 = 0

		System.Int32 int327 = netBuffer.WriteRangedInteger(local210, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_184FBF876:

		if (length3 == 0)
            goto INSN_184FBFC41
        endif
		Unity.Mathematics.int2 aiMove_Shared_Waypoint = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint <= 0x3200)
            goto INSN_184FBFA41
        endif
		System.Object[] local213 = new System.Object[4]

		if (local213 == 0)
            goto INSN_184FBF8E6
        endif

		if (local213 == 0)
            goto INSN_184FC14EF
        endif

		INSN_184FBF8E6:
		local213[0] = local213
		Unity.Mathematics.int2 aiMove_Shared_Waypoint2 = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_184FBF93A
        endif

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_184FC151B
        endif

		INSN_184FBF93A:
		local213[1] = aiMove_Shared_Waypoint2

		if (local216 == 0)
            goto INSN_184FBF989
        endif

		if (local216 == 0)
            goto INSN_184FC153B
        endif

		INSN_184FBF989:
		local213[2] = local216

		if (local218 == 0)
            goto INSN_184FBF9DC
        endif

		if (local218 == 0)
            goto INSN_184FC155B
        endif

		INSN_184FBF9DC:
		local213[3] = local218

		System.String string6 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local213) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string6) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_Waypoint3 = this.AiMove_Shared_Waypoint

		INSN_184FBFA41:
		ulong local223 = 0

		System.Int32 int328 = netBuffer.WriteRangedInteger(local223, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int329 = this.AiMove_Shared_Waypoint.y

		if (int329 <= 0x3200)
            goto INSN_184FBFC22
        endif
		System.Object[] local226 = new System.Object[4]

		if (local226 == 0)
            goto INSN_184FBFAC7
        endif

		if (local226 == 0)
            goto INSN_184FC157B
        endif

		INSN_184FBFAC7:
		local226[0] = local226
		System.Int32 int3210 = this.AiMove_Shared_Waypoint.y

		if (int3210 == 0)
            goto INSN_184FBFB1B
        endif

		if (int3210 == 0)
            goto INSN_184FC159B
        endif

		INSN_184FBFB1B:
		local226[1] = int3210

		if (local229 == 0)
            goto INSN_184FBFB6A
        endif

		if (local229 == 0)
            goto INSN_184FC15BB
        endif

		INSN_184FBFB6A:
		local226[2] = local229

		if (local231 == 0)
            goto INSN_184FBFBBD
        endif

		if (local231 == 0)
            goto INSN_184FC15DB
        endif

		INSN_184FBFBBD:
		local226[3] = local231

		System.String string7 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local226) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string7) //(Object message)
		System.Int32 int3211 = this.AiMove_Shared_Waypoint.y

		INSN_184FBFC22:
		ulong local236 = 0

		System.Int32 int3212 = netBuffer.WriteRangedInteger(local236, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_184FBFC41:

		if ( == 0)
            goto INSN_184FBFCA6
        endif
		System.Int32 44 = 44

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		if (int3212 == 0)
            goto INSN_184FBFCA6
        endif

		netBuffer.Write()
		System.Single single = this.DeathRagdollForce_Force.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.DeathRagdollForce_Force.z

		netBuffer.Write(single2) //(Single source)

		INSN_184FBFCA6:

		if ( == 0)
            goto INSN_184FBFE95
        endif
		System.Int32 45 = 45

		[instruction error - managed method being called is null]
		System.Int32 46 = 46

		[instruction error - managed method being called is null]
		System.Int32 47 = 47

		[instruction error - managed method being called is null]
		length3 = int3212
		System.Int32 48 = 48

		[instruction error - managed method being called is null]
		System.Int32 49 = 49

		[instruction error - managed method being called is null]
		System.Int32 50 = 50

		[instruction error - managed method being called is null]
		System.Int32 51 = 51

		[instruction error - managed method being called is null]
		System.Int32 52 = 52

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		int3212 = length3

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		if (int3212 == 0)
            goto INSN_184FBFDE7
        endif
		System.Single _Value6 = this.DynamicCollision_AgainstPlayers_HardnessThreshold._Value

		netBuffer.Write(_Value6) //(Single source)

		INSN_184FBFDE7:

		if (int3212 == 0)
            goto INSN_184FBFDFF
        endif
		System.Single _Value7 = this.DynamicCollision_AgainstPlayers_PushStrengthMax._Value

		netBuffer.Write(_Value7) //(Single source)

		INSN_184FBFDFF:

		if (length3 == 0)
            goto INSN_184FBFE17
        endif
		System.Single _Value8 = this.DynamicCollision_AgainstPlayers_PushStrengthMin._Value

		netBuffer.Write(_Value8) //(Single source)

		INSN_184FBFE17:

		if (int3212 == 0)
            goto INSN_184FBFE2F
        endif
		System.Single _Value9 = this.DynamicCollision_AgainstUnits_HardnessThreshold._Value

		netBuffer.Write(_Value9) //(Single source)

		INSN_184FBFE2F:

		if ( == 0)
            goto INSN_184FBFE48
        endif
		System.Single _Value10 = this.DynamicCollision_AgainstUnits_PushStrengthMax._Value

		netBuffer.Write(_Value10) //(Single source)

		INSN_184FBFE48:

		if ( == 0)
            goto INSN_184FBFE62
        endif
		System.Single _Value11 = this.DynamicCollision_AgainstUnits_PushStrengthMin._Value

		netBuffer.Write(_Value11) //(Single source)

		INSN_184FBFE62:

		if ( == 0)
            goto INSN_184FBFE7C
        endif
		System.Single dynamicCollision_AgainstUnits_RadiusVariation = this.DynamicCollision_AgainstUnits_RadiusVariation

		netBuffer.Write(dynamicCollision_AgainstUnits_RadiusVariation) //(Single source)

		INSN_184FBFE7C:

		if ( == 0)
            goto INSN_184FBFE95
        endif
		System.Boolean _Value12 = this.DynamicCollision_IsActive._Value

		netBuffer.Write(_Value12) //(Boolean value)

		INSN_184FBFE95:

		if ( == 0)
            goto INSN_184FBFED2
        endif
		System.Int32 53 = 53

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		if (int3212 == 0)
            goto INSN_184FBFED2
        endif

		netBuffer.Write()

		INSN_184FBFED2:

		if ( == 0)
            goto INSN_184FC042E
        endif
		System.Int32 55 = 55

		[instruction error - managed method being called is null]
		System.Int32 56 = 56

		[instruction error - managed method being called is null]
		System.Int32 57 = 57

		[instruction error - managed method being called is null]
		length3 = int3212
		System.Int32 58 = 58

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		int3212 = length3

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (int3212 == 0)
            goto INSN_184FBFF93
        endif
		System.Single _Value13 = this.Health_MaxHealth._Value

		netBuffer.Write(_Value13) //(Single source)

		INSN_184FBFF93:

		if (int3212 == 0)
            goto INSN_184FC01D9
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local32 > health_MaxRecoveryHealth)
            goto INSN_184FBFFBC
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184FC016A
        endif

		INSN_184FBFFBC:
		System.Object[] local295 = new System.Object[4]

		if (local295 == 0)
            goto INSN_184FC0010
        endif

		if (local295 == 0)
            goto INSN_184FC15FB
        endif

		INSN_184FC0010:
		local295[0] = local295
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local295 == 0)
            goto INSN_184FC0068
        endif

		if (local295 == 0)
            goto INSN_184FC1627
        endif

		INSN_184FC0068:
		local295[1] = local295

		if (local299 == 0)
            goto INSN_184FC00BA
        endif

		if (local299 == 0)
            goto INSN_184FC1647
        endif

		INSN_184FC00BA:
		local295[2] = local299

		if (local299 == 0)
            goto INSN_184FC010C
        endif

		if (local299 == 0)
            goto INSN_184FC1667
        endif

		INSN_184FC010C:
		local295[3] = local299

		System.String string8 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local295) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string8) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_184FC016A:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string8 != 0)
            goto INSN_184FC017E
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_184FC0182
        endif

		INSN_184FC017E:

		INSN_184FC0182:

		[instruction error - managed method being called is null]

		if (string8 != 0)
            goto INSN_184FC0195
        endif

		if (local32 <= 100000)
            goto INSN_184FC0198
        endif

		INSN_184FC0195:

		INSN_184FC0198:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local32, 100000, local308) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184FC01D9:

		if (length3 == 0)
            goto INSN_184FC01F1
        endif

		netBuffer.Write(local32) //(Double source)

		INSN_184FC01F1:

		if (int3212 == 0)
            goto INSN_184FC042E
        endif
		System.Single health_Value = this.Health_Value

		if (local32 > health_Value)
            goto INSN_184FC0211
        endif

		if (health_Value <= 100000)
            goto INSN_184FC03BF
        endif

		INSN_184FC0211:
		System.Object[] local311 = new System.Object[4]

		if (local311 == 0)
            goto INSN_184FC0265
        endif

		if (local311 == 0)
            goto INSN_184FC1687
        endif

		INSN_184FC0265:
		local311[0] = local311
		System.Single health_Value2 = this.Health_Value

		if (local311 == 0)
            goto INSN_184FC02BD
        endif

		if (local311 == 0)
            goto INSN_184FC16AD
        endif

		INSN_184FC02BD:
		local311[1] = local311

		if (local315 == 0)
            goto INSN_184FC030F
        endif

		if (local315 == 0)
            goto INSN_184FC16CD
        endif

		INSN_184FC030F:
		local311[2] = local315

		if (local315 == 0)
            goto INSN_184FC0361
        endif

		if (local315 == 0)
            goto INSN_184FC16ED
        endif

		INSN_184FC0361:
		local311[3] = local315

		System.String string9 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local311) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string9) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_184FC03BF:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string9 != 0)
            goto INSN_184FC03D3
        endif

		if (health_Value3 <= 100000)
            goto INSN_184FC03D7
        endif

		INSN_184FC03D3:

		INSN_184FC03D7:

		[instruction error - managed method being called is null]

		if (string9 != 0)
            goto INSN_184FC03EA
        endif

		if (local32 <= 100000)
            goto INSN_184FC03ED
        endif

		INSN_184FC03EA:

		INSN_184FC03ED:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local32, 100000, local324) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184FC042E:

		if ( == 0)
            goto INSN_184FC046C
        endif
		System.Int32 59 = 59

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_184FC046C
        endif
		System.Boolean _Value14 = this.Height_DisableCorrection._Value

		netBuffer.Write(_Value14) //(Boolean value)

		INSN_184FC046C:

		if ( == 0)
            goto INSN_184FC04AA
        endif
		System.Int32 60 = 60

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_184FC04AA
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_184FC04AA:

		if ( == 0)
            goto INSN_184FC04E8
        endif
		System.Int32 61 = 61

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_184FC04E8
        endif
		System.Boolean _Value15 = this.IsSpellControlled_Value._Value

		netBuffer.Write(_Value15) //(Boolean value)

		INSN_184FC04E8:

		if ( == 0)
            goto INSN_184FC0561
        endif
		System.Int32 62 = 62

		[instruction error - managed method being called is null]
		System.Int32 63 = 63

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_184FC054A
        endif
		System.Boolean _Value16 = this.MapCollision_FlyOnly._Value

		netBuffer.Write(_Value16) //(Boolean value)

		INSN_184FC054A:

		if (string9 == 0)
            goto INSN_184FC0561
        endif
		System.Boolean _Value17 = this.MapCollision_IsActive._Value

		netBuffer.Write(_Value17) //(Boolean value)

		INSN_184FC0561:

		if ( == 0)
            goto INSN_184FC05DB
        endif
		System.Int32 64 = 64

		[instruction error - managed method being called is null]
		System.Int32 65 = 65

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_184FC05C3
        endif
		System.Boolean _Value18 = this.Movement_CanMove._Value

		netBuffer.Write(_Value18) //(Boolean value)

		INSN_184FC05C3:

		if (string9 == 0)
            goto INSN_184FC05DB
        endif
		System.Single _Value19 = this.Movement_Speed._Value

		netBuffer.Write(_Value19) //(Single source)

		INSN_184FC05DB:

		if ( == 0)
            goto INSN_184FC0A00
        endif
		System.Int32 66 = 66

		[instruction error - managed method being called is null]
		System.Int32 67 = 67

		[instruction error - managed method being called is null]
		System.Int32 68 = 68

		[instruction error - managed method being called is null]
		System.Int32 69 = 69

		[instruction error - managed method being called is null]
		System.Int32 70 = 70

		[instruction error - managed method being called is null]
		System.Int32 71 = 71

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_184FC06D2
        endif

		netBuffer.Write(_Value19) //(Double source)

		INSN_184FC06D2:

		if (string9 == 0)
            goto INSN_184FC0716
        endif

		ProjectM.Network.NetworkSync.WriteDirection2D()

		INSN_184FC0716:

		if (string9 == 0)
            goto INSN_184FC095C
        endif
		System.Single networkInterpolated_Shared_ServerMoveVelocity = this.NetworkInterpolated_Shared_ServerMoveVelocity

		if (local32 > networkInterpolated_Shared_ServerMoveVelocity)
            goto INSN_184FC073F
        endif

		if (networkInterpolated_Shared_ServerMoveVelocity <= 15)
            goto INSN_184FC08ED
        endif

		INSN_184FC073F:
		System.Object[] local368 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		if (local368 == 0)
            goto INSN_184FC0795
        endif

		if (local368 == 0)
            goto INSN_184FC170D
        endif

		INSN_184FC0795:
		local368[0] = local368
		System.Single networkInterpolated_Shared_ServerMoveVelocity2 = this.NetworkInterpolated_Shared_ServerMoveVelocity

		if (local368 == 0)
            goto INSN_184FC07ED
        endif

		if (local368 == 0)
            goto INSN_184FC1733
        endif

		INSN_184FC07ED:
		local368[1] = local368

		if (local372 == 0)
            goto INSN_184FC083F
        endif

		if (local372 == 0)
            goto INSN_184FC1753
        endif

		INSN_184FC083F:
		local368[2] = local372

		if (local373 == 0)
            goto INSN_184FC088F
        endif

		if (local373 == 0)
            goto INSN_184FC1773
        endif

		INSN_184FC088F:
		local368[3] = local373

		System.String string10 = System.String.Format("Synced Float '(float)NetworkInterpolated_Shared_ServerMoveVelocity' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local368) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string10) //(Object message)
		System.Single networkInterpolated_Shared_ServerMoveVelocity3 = this.NetworkInterpolated_Shared_ServerMoveVelocity

		INSN_184FC08ED:
		networkInterpolated_Shared_ServerMoveVelocity2 = networkInterpolated_Shared_ServerMoveVelocity3

		[instruction error - managed method being called is null]

		if (string10 != 0)
            goto INSN_184FC0901
        endif

		if (networkInterpolated_Shared_ServerMoveVelocity3 <= 15)
            goto INSN_184FC0905
        endif

		INSN_184FC0901:

		INSN_184FC0905:

		[instruction error - managed method being called is null]

		if (string10 != 0)
            goto INSN_184FC0918
        endif

		if (local32 <= 15)
            goto INSN_184FC091B
        endif

		INSN_184FC0918:

		INSN_184FC091B:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local32, 15, local381) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184FC095C:

		if (string9 == 0)
            goto INSN_184FC0987
        endif

		netBuffer.Write()
		System.Single single3 = this.NetworkInterpolated_Shared_ServerPosition.y

		netBuffer.Write(single3) //(Single source)

		INSN_184FC0987:

		if ( == 0)
            goto INSN_184FC09C1
        endif
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteQuaternion2D()

		INSN_184FC09C1:

		if ( == 0)
            goto INSN_184FC09EE
        endif

		netBuffer.Write()
		System.Single single4 = this.NetworkInterpolated_Shared_ServerVelocity.y

		netBuffer.Write(single4) //(Single source)

		INSN_184FC09EE:
		System.Boolean networkInterpolated_Shared_Simulate = this.NetworkInterpolated_Shared_Simulate

		netBuffer.Write(networkInterpolated_Shared_Simulate) //(Boolean value)

		INSN_184FC0A00:

		if ( == 0)
            goto INSN_184FC0AB7
        endif
		System.Int32 73 = 73

		[instruction error - managed method being called is null]
		System.Int32 74 = 74

		[instruction error - managed method being called is null]
		System.Int32 75 = 75

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_184FC0A8A
        endif

		INSN_184FC0A8A:

		if (string10 == 0)
            goto INSN_184FC0AA1
        endif
		System.Boolean _Value20 = this.Stealthable_ModelInvisible._Value

		netBuffer.Write(_Value20) //(Boolean value)

		INSN_184FC0AA1:

		if (string10 == 0)
            goto INSN_184FC0AB7
        endif
		System.Int32 _Value21 = this.Stealthable_StealthBushId._Value

		netBuffer.Write(_Value21) //(Int32 source)

		INSN_184FC0AB7:

		if ( == 0)
            goto INSN_184FC0ECA
        endif
		System.Int32 76 = 76

		[instruction error - managed method being called is null]
		System.Int32 77 = 77

		[instruction error - managed method being called is null]
		System.Int32 78 = 78

		[instruction error - managed method being called is null]
		System.Int32 79 = 79

		[instruction error - managed method being called is null]
		System.Int32 80 = 80

		[instruction error - managed method being called is null]
		System.Int32 81 = 81

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_184FC0BED
        endif
		ulong local419 = 0
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteDirection2D()

		INSN_184FC0BED:

		if (string10 == 0)
            goto INSN_184FC0C06
        endif
		System.Boolean _Value22 = this.TargetDirection_CanRotate._Value

		netBuffer.Write(_Value22) //(Boolean value)

		INSN_184FC0C06:

		if (string10 == 0)
            goto INSN_184FC0E46
        endif
		System.Single targetDirection_DefaultRotationSpeed = this.TargetDirection_DefaultRotationSpeed

		if (local32 > targetDirection_DefaultRotationSpeed)
            goto INSN_184FC0C2F
        endif

		if (targetDirection_DefaultRotationSpeed <= 5000)
            goto INSN_184FC0DDD
        endif

		INSN_184FC0C2F:
		System.Object[] local425 = new System.Object[4]

		if (local425 == 0)
            goto INSN_184FC0C83
        endif

		if (local425 == 0)
            goto INSN_184FC1799
        endif

		INSN_184FC0C83:
		local425[0] = local425
		System.Single targetDirection_DefaultRotationSpeed2 = this.TargetDirection_DefaultRotationSpeed

		if (local425 == 0)
            goto INSN_184FC0CDB
        endif

		if (local425 == 0)
            goto INSN_184FC17B9
        endif

		INSN_184FC0CDB:
		local425[1] = local425

		if (local429 == 0)
            goto INSN_184FC0D2D
        endif

		if (local429 == 0)
            goto INSN_184FC17D9
        endif

		INSN_184FC0D2D:
		local425[2] = local429

		if (local429 == 0)
            goto INSN_184FC0D7F
        endif

		if (local429 == 0)
            goto INSN_184FC17F9
        endif

		INSN_184FC0D7F:
		local425[3] = local429

		System.String string11 = System.String.Format("Synced Float '(float)TargetDirection_DefaultRotationSpeed' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local425) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string11) //(Object message)
		System.Single targetDirection_DefaultRotationSpeed3 = this.TargetDirection_DefaultRotationSpeed

		INSN_184FC0DDD:
		targetDirection_DefaultRotationSpeed2 = targetDirection_DefaultRotationSpeed3

		System.Boolean isNaN = System.Single.IsNaN(targetDirection_DefaultRotationSpeed2) //(Single f)

		if (isNaN != False)
            goto INSN_184FC0DF1
        endif

		if (targetDirection_DefaultRotationSpeed3 <= 5000)
            goto INSN_184FC0DF5
        endif

		INSN_184FC0DF1:

		INSN_184FC0DF5:
		ulong local437 = 0

		System.Boolean isNaN2 = System.Single.IsNaN(5000) //(Single f)

		if (isNaN2 != False)
            goto INSN_184FC0E08
        endif

		if (local32 <= 5000)
            goto INSN_184FC0E0B
        endif

		INSN_184FC0E08:

		INSN_184FC0E0B:
		ulong local439 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local32, 5000, local439) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184FC0E46:

		if (string10 == 0)
            goto INSN_184FC0E99
        endif
		ulong local442 = 0
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteDirection2D(netBuffer, local437, 12, local442) //(NetBufferOut& netBuffer, float2& direction, Int32 numOfBits, Boolean canBeZero)

		INSN_184FC0E99:

		if ( == 0)
            goto INSN_184FC0EB1
        endif
		System.Boolean _Value23 = this.TargetDirection_ForceRotateTowardsMovement._Value

		netBuffer.Write(_Value23) //(Boolean value)

		INSN_184FC0EB1:

		if ( == 0)
            goto INSN_184FC0ECA
        endif
		System.Boolean _Value24 = this.TargetDirection_RotateTowardsMouse._Value

		netBuffer.Write(_Value24) //(Boolean value)

		INSN_184FC0ECA:

		if ( == 0)
            goto INSN_184FC0F43
        endif
		System.Int32 82 = 82

		[instruction error - managed method being called is null]

		netBuffer.Write(isNaN2) //(Boolean value)

		if (isNaN2 == False)
            goto INSN_184FC0F43
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean7 = .TryAdd()

		INSN_184FC0F43:

		if ( == 0)
            goto INSN_184FC0F90
        endif
		System.Int32 83 = 83

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean7) //(Boolean value)

		if (boolean7 == False)
            goto INSN_184FC0F90
        endif

		System.Int32 int3213 = netBuffer.WriteRangedInteger()

		INSN_184FC0F90:

		if ( == 0)
            goto INSN_184FC11A6
        endif
		System.Int32 84 = 84

		[instruction error - managed method being called is null]

		netBuffer.Write(int3213) //(Boolean value)

		if (int3213 == 0)
            goto INSN_184FC11A6
        endif
		System.Int32 unitLevel_Level = this.UnitLevel_Level

		if (unitLevel_Level <= 200)
            goto INSN_184FC1183
        endif
		System.Object[] local462 = new System.Object[4]

		if (local462 == 0)
            goto INSN_184FC1031
        endif

		if (local462 == 0)
            goto INSN_184FC1819
        endif

		INSN_184FC1031:
		local462[0] = local462
		System.Int32 unitLevel_Level2 = this.UnitLevel_Level

		if (unitLevel_Level2 == 0)
            goto INSN_184FC1083
        endif

		if (unitLevel_Level2 == 0)
            goto INSN_184FC183F
        endif

		INSN_184FC1083:
		local462[1] = unitLevel_Level2

		if (local466 == 0)
            goto INSN_184FC10D5
        endif

		if (local466 == 0)
            goto INSN_184FC185F
        endif

		INSN_184FC10D5:
		local462[2] = local466

		if (local468 == 0)
            goto INSN_184FC1124
        endif

		if (local468 == 0)
            goto INSN_184FC187F
        endif

		INSN_184FC1124:
		local462[3] = local468

		System.String string12 = System.String.Format("Synced Integer '(int)UnitLevel_Level' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local462) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string12) //(Object message)
		System.Int32 unitLevel_Level3 = this.UnitLevel_Level

		INSN_184FC1183:
		ulong local475 = 0

		System.Int32 int3214 = netBuffer.WriteRangedInteger(local475, 200, 200) //(Int32 min, Int32 max, Int32 value)

		INSN_184FC11A6:

		if ( == 0)
            goto INSN_184FC1220
        endif
		System.Int32 85 = 85

		[instruction error - managed method being called is null]
		System.Int32 86 = 86

		[instruction error - managed method being called is null]

		netBuffer.Write(int3214) //(Boolean value)

		netBuffer.Write(int3214) //(Boolean value)

		if (int3214 == 0)
            goto INSN_184FC1208
        endif
		System.Boolean _Value25 = this.Vision_FlyingHeightVision._Value

		netBuffer.Write(_Value25) //(Boolean value)

		INSN_184FC1208:

		if (int3214 == 0)
            goto INSN_184FC1220
        endif
		System.Single _Value26 = this.Vision_Range._Value

		netBuffer.Write(_Value26) //(Single source)

		INSN_184FC1220:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ddgcjciic
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 20 = 20
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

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
                goto INSN_184FBD2F8
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184FBD2F8:

		    if (boolean3 == False)
                goto INSN_184FBD359
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local73 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184FBD359:
		    ulong local74 = 0

		    if (boolean4 == False)
                goto INSN_184FBD371
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184FBD371:

		    if ( == 0)
                goto INSN_184FBD3BC
            endif
		    ulong local77 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local77, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_184FBD3BC:

		    if ( == 0)
                goto INSN_184FBD3EC
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_184FBD3EC:

		    if ( == 0)
                goto INSN_184FBD42F
            endif
		    ulong local84 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local84, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_184FBD42F:

		    if ( == 0)
                goto INSN_184FBD443
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_184FBD443:

		    if ( == 0)
                goto INSN_184FBD472
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_184FBD472:

		    if ( == 0)
                goto INSN_184FBD4B5
            endif
		    ulong local91 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local91, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_184FBD4B5:

		    if ( == 0)
                goto INSN_184FBD512
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184FBD512:

		    if ( == 0)
                goto INSN_184FBD526
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_184FBD526:

		    if ( == 0)
                goto INSN_184FBD53A
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_184FBD53A:

		    if ( == 0)
                goto INSN_184FBD56A
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_184FBD56A:

		    if ( == 0)
                goto INSN_184FBD59A
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_184FBD59A:

		    if ( == 0)
                goto INSN_184FBD5CA
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_184FBD5CA:
		endif
        

		if ( == 0)
            goto INSN_184FBD6D4
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_184FBD6D4
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local125 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local125) //(T elem)
		local5 += 1

		INSN_184FBD6D4:

		if ( == 0)
            goto INSN_184FBD80D
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184FBD72D
        endif
		ulong local137 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local137, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_184FBD72D:

		if (boolean20 == False)
            goto INSN_184FBD78D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184FBD78D:

		if (boolean21 == False)
            goto INSN_184FBD7F0
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184FBD7F0:

		if (boolean22 == False)
            goto INSN_184FBD80D
        endif
		ulong local150 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local150, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_184FBD80D:

		if ( == 0)
            goto INSN_184FBD8C4
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_184FBD88B
        endif
		ulong local161 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local161, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local164 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local164, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_184FBD88B:

		if (boolean24 == False)
            goto INSN_184FBD8C4
        endif
		ulong local167 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local167, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local170 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local170, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_184FBD8C4:

		if ( == 0)
            goto INSN_184FBD911
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_184FBD911
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single8

		System.Single single9 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single10

		INSN_184FBD911:

		if ( == 0)
            goto INSN_184FBDAFE
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean23 = boolean28

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		boolean24 = boolean29

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean21 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean22 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184FBD9B9
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_184FBD9B9:

		if (boolean24 == False)
            goto INSN_184FBD9EE
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single11 = single12

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_184FBD9EE:

		if (boolean21 == False)
            goto INSN_184FBDA23
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single11 = single13

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_184FBDA23:

		if (boolean22 == False)
            goto INSN_184FBDA58
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single11 = single14

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_184FBDA58:

		if ( == 0)
            goto INSN_184FBDA8E
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single11 = single15

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_184FBDA8E:

		if ( == 0)
            goto INSN_184FBDAC4
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single11 = single16

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_184FBDAC4:

		if ( == 0)
            goto INSN_184FBDADD
        endif

		System.Single single17 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single17

		INSN_184FBDADD:

		if ( == 0)
            goto INSN_184FBDAFE
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean36) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_184FBDAFE:

		if ( == 0)
            goto INSN_184FBDB41
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		if (boolean37 == False)
            goto INSN_184FBDB41
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3213.
		this.FactionReference_FactionGuid._Identifier = int3213

		INSN_184FBDB41:

		if ( == 0)
            goto INSN_184FBDC78
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()
		boolean23 = boolean38

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		boolean24 = boolean39

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean21 = boolean40

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		boolean22 = boolean41

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean42

		if (boolean23 == False)
            goto INSN_184FBDBC6
        endif

		System.Single single18 = netBuffer.ReadFloat()
		single11 = single18

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_184FBDBC6:

		if (boolean24 == False)
            goto INSN_184FBDC17
        endif
		ulong local253 = 0

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local253, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single19

		INSN_184FBDC17:

		if (boolean21 == False)
            goto INSN_184FBDC2F
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184FBDC2F:

		if (boolean22 == False)
            goto INSN_184FBDC78
        endif
		ulong local258 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local258, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single20

		INSN_184FBDC78:

		if ( == 0)
            goto INSN_184FBDCAF
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		if (boolean43 == False)
            goto INSN_184FBDCAF
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean44) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_184FBDCAF:

		if ( == 0)
            goto INSN_184FBDCD4
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		if (boolean45 == False)
            goto INSN_184FBDCD4
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_184FBDCD4:

		if ( == 0)
            goto INSN_184FBDD03
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		if (boolean46 == False)
            goto INSN_184FBDD03
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean47) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_184FBDD03:

		if ( == 0)
            goto INSN_184FBDD62
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		boolean23 = boolean48

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		boolean24 = boolean49

		if (boolean23 == False)
            goto INSN_184FBDD42
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean50) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_184FBDD42:

		if (boolean24 == False)
            goto INSN_184FBDD62
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_184FBDD62:

		if ( == 0)
            goto INSN_184FBDDD6
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean23 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean24 = boolean53

		if (boolean23 == False)
            goto INSN_184FBDDA1
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean54) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_184FBDDA1:

		if (boolean24 == False)
            goto INSN_184FBDDD6
        endif

		System.Single single21 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single21) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_184FBDDD6:

		if ( == 0)
            goto INSN_184FBDF94
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()
		boolean23 = boolean55

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean24 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean21 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()
		boolean22 = boolean58

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184FBDE47
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_184FBDE47:

		if (boolean24 == False)
            goto INSN_184FBDE9C
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single21

		INSN_184FBDE9C:

		if (boolean21 == False)
            goto INSN_184FBDEEA
        endif
		ulong local317 = 0

		System.Single single22 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local317, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single22

		INSN_184FBDEEA:

		if (boolean22 == False)
            goto INSN_184FBDF15
        endif

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single23

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single24

		INSN_184FBDF15:

		if ( == 0)
            goto INSN_184FBDF57
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant201

		INSN_184FBDF57:

		if ( == 0)
            goto INSN_184FBDF83
        endif

		System.Single single25 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single25

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single26

		INSN_184FBDF83:

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean61

		INSN_184FBDF94:

		if ( == 0)
            goto INSN_184FBE039
        endif

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		boolean23 = boolean62

		System.Boolean boolean63 = netBuffer.ReadBoolean()
		boolean24 = boolean63

		System.Boolean boolean64 = netBuffer.ReadBoolean()
		boolean21 = boolean64

		if (boolean23 == False)
            goto INSN_184FBDFE5
        endif

		System.Boolean boolean65 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean65) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_184FBDFE5:

		if (boolean24 == False)
            goto INSN_184FBE005
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean66) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_184FBE005:

		if (boolean21 == False)
            goto INSN_184FBE039
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.Stealthable_StealthBushId._Identifier = int3214

		INSN_184FBE039:

		if ( == 0)
            goto INSN_184FBE1E9
        endif

		System.Boolean boolean67 = netBuffer.ReadBoolean()
		boolean23 = boolean67

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean24 = boolean68

		System.Boolean boolean69 = netBuffer.ReadBoolean()
		boolean21 = boolean69

		System.Boolean boolean70 = netBuffer.ReadBoolean()
		boolean22 = boolean70

		System.Boolean boolean71 = netBuffer.ReadBoolean()

		System.Boolean boolean72 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184FBE0E7
        endif
		ulong local362 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local362) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single26
		this.TargetDirection_AimDirection.z = local317

		INSN_184FBE0E7:

		if (boolean24 == False)
            goto INSN_184FBE107
        endif

		System.Boolean boolean73 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean73) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_184FBE107:

		if (boolean21 == False)
            goto INSN_184FBE152
        endif
		ulong local368 = 0
		ulong local369 = 0

		System.Single single27 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local369, 5000, local368) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single27

		INSN_184FBE152:

		if (boolean22 == False)
            goto INSN_184FBE1A7
        endif
		ulong local373 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local373) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single27
		this.TargetDirection_Direction.z = local369

		INSN_184FBE1A7:

		if ( == 0)
            goto INSN_184FBE1C8
        endif

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean74) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_184FBE1C8:

		if ( == 0)
            goto INSN_184FBE1E9
        endif

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean75) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_184FBE1E9:

		if ( == 0)
            goto INSN_184FBE26B
        endif

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		if (boolean76 == False)
            goto INSN_184FBE26B
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'580' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_184FBE26B:

		if ( == 0)
            goto INSN_184FBE2A1
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		if (boolean77 == False)
            goto INSN_184FBE2A1
        endif
		ulong local394 = 0

		System.Int32 int3215 = netBuffer.ReadRangedInteger(local394, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3215

		INSN_184FBE2A1:

		if ( == 0)
            goto INSN_184FBE2CF
        endif

		System.Boolean boolean78 = netBuffer.ReadBoolean()

		if (boolean78 == False)
            goto INSN_184FBE2CF
        endif
		ulong local399 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local399, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int3216

		INSN_184FBE2CF:

		if ( == 0)
            goto INSN_184FBE343
        endif


