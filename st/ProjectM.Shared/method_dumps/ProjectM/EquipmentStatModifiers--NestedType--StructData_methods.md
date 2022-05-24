Type: StructData


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentStatModifiers/StructData
	static System.Void Serialize(ProjectM.EquipmentStatModifiers/StructData& settings, Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteHalf()
		Unity.Mathematics.half maxHealthModifier = settings.MaxHealthModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, maxHealthModifier) //(NetBufferOut& netBuffer, half half)
		Unity.Mathematics.half resourceYieldModifier = settings.ResourceYieldModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, resourceYieldModifier) //(NetBufferOut& netBuffer, half half)
		Unity.Mathematics.half physicalPowerModifier = settings.PhysicalPowerModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, physicalPowerModifier) //(NetBufferOut& netBuffer, half half)
		Unity.Mathematics.half spellPowerModifier = settings.SpellPowerModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, spellPowerModifier) //(NetBufferOut& netBuffer, half half)
		Unity.Mathematics.half siegePowerModifier = settings.SiegePowerModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, siegePowerModifier) //(NetBufferOut& netBuffer, half half)
		Unity.Mathematics.half movementSpeedModifier = settings.MovementSpeedModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, movementSpeedModifier) //(NetBufferOut& netBuffer, half half)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentStatModifiers/StructData
	static ProjectM.EquipmentStatModifiers/StructData Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		if (constant1 == 0)
		endif
        

		Unity.Mathematics.half half = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half2 = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half3 = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half4 = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half5 = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half6 = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half7 = ProjectM.Network.NetworkSync.ReadHalf()
		netBuffer. = half5
		netBuffer. = half7
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentStatModifiers/StructData
	System.Void AppendToString(System.Text.StringBuilder stringBuilder, System.String prefix)
		ulong local4 = 0

		System.String string = System.String.Format()

		System.Text.StringBuilder stringBuilder = stringBuilder.AppendLine(string) //(String value)
		Unity.Mathematics.half maxHealthModifier = this.MaxHealthModifier

		System.String string2 = System.String.Format("{0}.{1}: {2}", prefix, "MaxHealthModifier", maxHealthModifier) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string2) //(String value)
		Unity.Mathematics.half resourceYieldModifier = this.ResourceYieldModifier

		System.String string3 = System.String.Format("{0}.{1}: {2}", prefix, "ResourceYieldModifier", resourceYieldModifier) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string3) //(String value)
		Unity.Mathematics.half physicalPowerModifier = this.PhysicalPowerModifier

		System.String string4 = System.String.Format("{0}.{1}: {2}", prefix, "PhysicalPowerModifier", physicalPowerModifier) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string4) //(String value)
		Unity.Mathematics.half spellPowerModifier = this.SpellPowerModifier

		System.String string5 = System.String.Format("{0}.{1}: {2}", prefix, "SpellPowerModifier", spellPowerModifier) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string5) //(String value)
		Unity.Mathematics.half siegePowerModifier = this.SiegePowerModifier

		System.String string6 = System.String.Format("{0}.{1}: {2}", prefix, "SiegePowerModifier", siegePowerModifier) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string6) //(String value)
		Unity.Mathematics.half movementSpeedModifier = this.MovementSpeedModifier

		System.String string7 = System.String.Format("{0}.{1}: {2}", prefix, "MovementSpeedModifier", movementSpeedModifier) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string7) //(String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentStatModifiers/StructData
	System.Void ClampValues()
		System.Int64 local2 = 0x38000000
		local2 += constant1

		[instruction error - managed method being called is null]

		if (constant1 == 0)
		endif
        

		[instruction error - managed method being called is null]

		if (constant1 != 0)
            goto INSN_18078742B
        endif

		INSN_18078742B:
		Unity.Mathematics.half maxHealthModifier = this.MaxHealthModifier
		this.MaxEnergyModifier = constant1
		System.UInt16 local8 = maxHealthModifier.value
		local2 += local8

		[instruction error - managed method being called is null]

		if (local8 != constant11)
            goto INSN_1807874BD
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1807874C1
        endif

		INSN_1807874BD:

		INSN_1807874C1:

		[instruction error - managed method being called is null]

		if (local8 != constant12)
            goto INSN_1807874D6
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1807874DA
        endif

		INSN_1807874D6:

		INSN_1807874DA:
		Unity.Mathematics.half resourceYieldModifier = this.ResourceYieldModifier
		this.MaxHealthModifier = local8
		System.UInt16 local13 = resourceYieldModifier.value
		local8 = local13
		local2 += local13

		[instruction error - managed method being called is null]

		if (local13 != constant15)
            goto INSN_180787567
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_18078756B
        endif

		INSN_180787567:

		INSN_18078756B:

		[instruction error - managed method being called is null]

		if (local13 != constant16)
            goto INSN_180787580
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_180787584
        endif

		INSN_180787580:

		INSN_180787584:
		Unity.Mathematics.half physicalPowerModifier = this.PhysicalPowerModifier
		this.ResourceYieldModifier = local13
		System.UInt16 local18 = physicalPowerModifier.value
		local8 = local18
		local2 += local18

		[instruction error - managed method being called is null]

		if (local18 != constant19)
            goto INSN_180787611
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_180787615
        endif

		INSN_180787611:

		INSN_180787615:

		[instruction error - managed method being called is null]

		if (local18 != constant20)
            goto INSN_18078762A
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_18078762E
        endif

		INSN_18078762A:

		INSN_18078762E:
		Unity.Mathematics.half spellPowerModifier = this.SpellPowerModifier
		this.PhysicalPowerModifier = local18
		System.UInt16 local23 = spellPowerModifier.value
		local8 = local23
		local2 += local23

		[instruction error - managed method being called is null]

		if (local23 != constant23)
            goto INSN_1807876BB
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1807876BF
        endif

		INSN_1807876BB:

		INSN_1807876BF:

		[instruction error - managed method being called is null]

		if (local23 != constant24)
            goto INSN_1807876D4
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1807876D8
        endif

		INSN_1807876D4:

		INSN_1807876D8:
		Unity.Mathematics.half siegePowerModifier = this.SiegePowerModifier
		this.SpellPowerModifier = local23
		System.UInt16 local28 = siegePowerModifier.value
		local8 = local28
		local2 += local28

		[instruction error - managed method being called is null]

		if (local28 != constant27)
            goto INSN_180787765
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_180787769
        endif

		INSN_180787765:

		INSN_180787769:

		[instruction error - managed method being called is null]

		if (local28 != constant28)
            goto INSN_18078777E
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_180787782
        endif

		INSN_18078777E:

		INSN_180787782:
		Unity.Mathematics.half movementSpeedModifier = this.MovementSpeedModifier
		this.SiegePowerModifier = local28
		System.UInt16 local33 = movementSpeedModifier.value
		local8 = local33
		local2 += local33

		System.Boolean isNaN = System.Single.IsNaN(0.009999999776482582) //(Single f)

		if (isNaN != False)
            goto INSN_180787807
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_18078780B
        endif

		INSN_180787807:

		INSN_18078780B:

		System.Boolean isNaN2 = System.Single.IsNaN(10) //(Single f)

		if (isNaN2 != False)
            goto INSN_180787820
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_180787824
        endif

		INSN_180787820:

		INSN_180787824:
		this.MovementSpeedModifier = isNaN2
		return


