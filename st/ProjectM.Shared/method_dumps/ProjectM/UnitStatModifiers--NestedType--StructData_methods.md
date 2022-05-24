Type: StructData


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitStatModifiers/StructData
	static System.Void Serialize(ProjectM.UnitStatModifiers/StructData& settings, Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteHalf()
		Unity.Mathematics.half powerModifier = settings.PowerModifier

		ProjectM.Network.NetworkSync.WriteHalf(netBuffer, powerModifier) //(NetBufferOut& netBuffer, half half)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitStatModifiers/StructData
	static ProjectM.UnitStatModifiers/StructData Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		Unity.Mathematics.half half = ProjectM.Network.NetworkSync.ReadHalf(netBuffer) //(NetBufferIn& netBuffer)

		Unity.Mathematics.half half2 = ProjectM.Network.NetworkSync.ReadHalf(netBuffer) //(NetBufferIn& netBuffer)
		return half



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitStatModifiers/StructData
	System.Void ClampValues()
		System.Int64 local2 = 0x38000000
		local2 += constant1

		[instruction error - managed method being called is null]

		if (constant1 == 0)
		endif
        

		[instruction error - managed method being called is null]

		if (constant1 != 0)
            goto INSN_1808C01DF
        endif

		INSN_1808C01DF:
		ulong local7 = 0
		Unity.Mathematics.half powerModifier = this.PowerModifier
		this.MaxHealthModifier = local7
		System.UInt16 local10 = powerModifier.value
		local2 += local10

		[instruction error - managed method being called is null]

		if (local10 != constant11)
            goto INSN_1808C0270
        endif

		if (powerModifier <= 10)
            goto INSN_1808C0274
        endif

		INSN_1808C0270:

		INSN_1808C0274:

		System.Boolean isNaN = System.Single.IsNaN(10) //(Single f)

		if (isNaN != False)
            goto INSN_1808C0287
        endif

		INSN_1808C0287:
		this.PowerModifier = local7
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitStatModifiers/StructData
	System.Void AppendToString(System.Text.StringBuilder stringBuilder, System.String prefix)

		System.String string = System.String.Format()

		System.Text.StringBuilder stringBuilder = stringBuilder.AppendLine(string) //(String value)
		Unity.Mathematics.half powerModifier = this.PowerModifier

		System.String string2 = System.String.Format("{0}.{1}: {2}", prefix, "PowerModifier", powerModifier) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string2) //(String value)
		return
		throw new System.NullReferenceException()


