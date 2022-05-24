Type: StructData


	Generated Pseudocode:

	Declaring Type: ProjectM.VampireStatModifiers/StructData
	static System.Void Serialize(ProjectM.VampireStatModifiers/StructData& settings, Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteHalf()
		Unity.Mathematics.half maxEnergyModifier = settings.MaxEnergyModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, maxEnergyModifier) //(NetBufferOut& netBuffer, half half)
		Unity.Mathematics.half physicalPowerModifier = settings.PhysicalPowerModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, physicalPowerModifier) //(NetBufferOut& netBuffer, half half)
		Unity.Mathematics.half spellPowerModifier = settings.SpellPowerModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, spellPowerModifier) //(NetBufferOut& netBuffer, half half)
		Unity.Mathematics.half resourcePowerModifier = settings.ResourcePowerModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, resourcePowerModifier) //(NetBufferOut& netBuffer, half half)
		Unity.Mathematics.half siegePowerModifier = settings.SiegePowerModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, siegePowerModifier) //(NetBufferOut& netBuffer, half half)
		Unity.Mathematics.half damageReceivedModifier = settings.DamageReceivedModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, damageReceivedModifier) //(NetBufferOut& netBuffer, half half)
		Unity.Mathematics.half reviveCancelDelay = settings.ReviveCancelDelay

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, reviveCancelDelay) //(NetBufferOut& netBuffer, half half)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireStatModifiers/StructData
	static ProjectM.VampireStatModifiers/StructData Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		Unity.Mathematics.half half = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half2 = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half3 = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half4 = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half5 = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half6 = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half7 = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half8 = ProjectM.Network.NetworkSync.ReadHalf()
		netBuffer.m_data = half
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireStatModifiers/StructData
	System.Void AppendToString(System.Text.StringBuilder stringBuilder, System.String prefix)
		ulong local4 = 0

		System.String string = System.String.Format()

		System.Text.StringBuilder stringBuilder = stringBuilder.AppendLine(string) //(String value)
		Unity.Mathematics.half physicalPowerModifier = this.PhysicalPowerModifier

		System.String string2 = System.String.Format("{0}.{1}: {2}", prefix, "PhysicalPowerModifier", physicalPowerModifier) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string2) //(String value)
		Unity.Mathematics.half spellPowerModifier = this.SpellPowerModifier

		System.String string3 = System.String.Format("{0}.{1}: {2}", prefix, "SpellPowerModifier", spellPowerModifier) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string3) //(String value)
		Unity.Mathematics.half resourcePowerModifier = this.ResourcePowerModifier

		System.String string4 = System.String.Format("{0}.{1}: {2}", prefix, "ResourcePowerModifier", resourcePowerModifier) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string4) //(String value)
		Unity.Mathematics.half siegePowerModifier = this.SiegePowerModifier

		System.String string5 = System.String.Format("{0}.{1}: {2}", prefix, "SiegePowerModifier", siegePowerModifier) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string5) //(String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireStatModifiers/StructData
	System.Void ClampValues()
		System.Int64 local2 = 0x38000000
		local2 += constant1

		[instruction error - managed method being called is null]

		if (constant1 == 0)
		endif
        

		[instruction error - managed method being called is null]

		if (constant1 != 0)
            goto INSN_1827FC9DB
        endif

		INSN_1827FC9DB:
		Unity.Mathematics.half maxEnergyModifier = this.MaxEnergyModifier
		this.MaxHealthModifier = constant1
		System.UInt16 local8 = maxEnergyModifier.value
		local2 += local8

		[instruction error - managed method being called is null]

		if (local8 != constant11)
            goto INSN_1827FCA6D
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1827FCA71
        endif

		INSN_1827FCA6D:

		INSN_1827FCA71:

		[instruction error - managed method being called is null]

		if (local8 != constant12)
            goto INSN_1827FCA86
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1827FCA8A
        endif

		INSN_1827FCA86:

		INSN_1827FCA8A:
		Unity.Mathematics.half physicalPowerModifier = this.PhysicalPowerModifier
		this.MaxEnergyModifier = local8
		System.UInt16 local13 = physicalPowerModifier.value
		local8 = local13
		local2 += local13

		[instruction error - managed method being called is null]

		if (local13 != constant15)
            goto INSN_1827FCB17
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1827FCB1B
        endif

		INSN_1827FCB17:

		INSN_1827FCB1B:

		[instruction error - managed method being called is null]

		if (local13 != constant16)
            goto INSN_1827FCB30
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1827FCB34
        endif

		INSN_1827FCB30:

		INSN_1827FCB34:
		Unity.Mathematics.half spellPowerModifier = this.SpellPowerModifier
		this.PhysicalPowerModifier = local13
		System.UInt16 local18 = spellPowerModifier.value
		local8 = local18
		local2 += local18

		[instruction error - managed method being called is null]

		if (local18 != constant19)
            goto INSN_1827FCBC1
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1827FCBC5
        endif

		INSN_1827FCBC1:

		INSN_1827FCBC5:

		[instruction error - managed method being called is null]

		if (local18 != constant20)
            goto INSN_1827FCBDA
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1827FCBDE
        endif

		INSN_1827FCBDA:

		INSN_1827FCBDE:
		Unity.Mathematics.half resourcePowerModifier = this.ResourcePowerModifier
		this.SpellPowerModifier = local18
		System.UInt16 local23 = resourcePowerModifier.value
		local8 = local23
		local2 += local23

		[instruction error - managed method being called is null]

		if (local23 != constant23)
            goto INSN_1827FCC6B
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1827FCC6F
        endif

		INSN_1827FCC6B:

		INSN_1827FCC6F:

		[instruction error - managed method being called is null]

		if (local23 != constant24)
            goto INSN_1827FCC84
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1827FCC88
        endif

		INSN_1827FCC84:

		INSN_1827FCC88:
		Unity.Mathematics.half siegePowerModifier = this.SiegePowerModifier
		this.ResourcePowerModifier = local23
		System.UInt16 local28 = siegePowerModifier.value
		local8 = local28
		local2 += local28

		System.Boolean isNaN = System.Single.IsNaN(0.009999999776482582) //(Single f)

		if (isNaN != False)
            goto INSN_1827FCD0D
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1827FCD11
        endif

		INSN_1827FCD0D:

		INSN_1827FCD11:

		System.Boolean isNaN2 = System.Single.IsNaN(10) //(Single f)

		if (isNaN2 != False)
            goto INSN_1827FCD26
        endif

		if (0.009999999776482582 <= 10)
            goto INSN_1827FCD2A
        endif

		INSN_1827FCD26:

		INSN_1827FCD2A:
		this.SiegePowerModifier = isNaN2
		return


