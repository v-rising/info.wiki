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
            goto INSN_181CEFCDB
        endif

		INSN_181CEFCDB:
		Unity.Mathematics.half maxHealthModifier = this.MaxHealthModifier
		this.MaxEnergyModifier = constant1
		System.UInt16 local8 = maxHealthModifier.value
		local2 += local8

		[instruction error - managed method being called is null]

		if (local8 != constant11)
            goto INSN_181CEFD6D
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_181CEFD71
        endif

		INSN_181CEFD6D:

		INSN_181CEFD71:

		[instruction error - managed method being called is null]

		if (local8 != constant12)
            goto INSN_181CEFD86
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_181CEFD8A
        endif

		INSN_181CEFD86:

		INSN_181CEFD8A:
		Unity.Mathematics.half resourceYieldModifier = this.ResourceYieldModifier
		this.MaxHealthModifier = local8
		System.UInt16 local13 = resourceYieldModifier.value
		local8 = local13
		local2 += local13

		[instruction error - managed method being called is null]

		if (local13 != constant15)
            goto INSN_181CEFE17
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_181CEFE1B
        endif

		INSN_181CEFE17:

		INSN_181CEFE1B:

		[instruction error - managed method being called is null]

		if (local13 != constant16)
            goto INSN_181CEFE30
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_181CEFE34
        endif

		INSN_181CEFE30:

		INSN_181CEFE34:
		Unity.Mathematics.half physicalPowerModifier = this.PhysicalPowerModifier
		this.ResourceYieldModifier = local13
		System.UInt16 local18 = physicalPowerModifier.value
		local8 = local18
		local2 += local18

		[instruction error - managed method being called is null]

		if (local18 != constant19)
            goto INSN_181CEFEC1
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_181CEFEC5
        endif

		INSN_181CEFEC1:

		INSN_181CEFEC5:

		[instruction error - managed method being called is null]

		if (local18 != constant20)
            goto INSN_181CEFEDA
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_181CEFEDE
        endif

		INSN_181CEFEDA:

		INSN_181CEFEDE:
		Unity.Mathematics.half spellPowerModifier = this.SpellPowerModifier
		this.PhysicalPowerModifier = local18
		System.UInt16 local23 = spellPowerModifier.value
		local8 = local23
		local2 += local23

		[instruction error - managed method being called is null]

		if (local23 != constant23)
            goto INSN_181CEFF6B
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_181CEFF6F
        endif

		INSN_181CEFF6B:

		INSN_181CEFF6F:

		[instruction error - managed method being called is null]

		if (local23 != constant24)
            goto INSN_181CEFF84
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_181CEFF88
        endif

		INSN_181CEFF84:

		INSN_181CEFF88:
		Unity.Mathematics.half siegePowerModifier = this.SiegePowerModifier
		this.SpellPowerModifier = local23
		System.UInt16 local28 = siegePowerModifier.value
		local8 = local28
		local2 += local28

		[instruction error - managed method being called is null]

		if (local28 != constant27)
            goto INSN_181CF0015
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_181CF0019
        endif

		INSN_181CF0015:

		INSN_181CF0019:

		[instruction error - managed method being called is null]

		if (local28 != constant28)
            goto INSN_181CF002E
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_181CF0032
        endif

		INSN_181CF002E:

		INSN_181CF0032:
		Unity.Mathematics.half movementSpeedModifier = this.MovementSpeedModifier
		this.SiegePowerModifier = local28
		System.UInt16 local33 = movementSpeedModifier.value
		local8 = local33
		local2 += local33

		System.Boolean isNaN = System.Single.IsNaN(0.009999999776482582) //(Single f)

		if (isNaN != False)
            goto INSN_181CF00B7
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_181CF00BB
        endif

		INSN_181CF00B7:

		INSN_181CF00BB:

		System.Boolean isNaN2 = System.Single.IsNaN(10) //(Single f)

		if (isNaN2 != False)
            goto INSN_181CF00D0
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_181CF00D4
        endif

		INSN_181CF00D0:

		INSN_181CF00D4:
		this.MovementSpeedModifier = isNaN2
		return


