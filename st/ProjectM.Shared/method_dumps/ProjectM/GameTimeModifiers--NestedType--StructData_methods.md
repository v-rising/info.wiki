Type: StructData


	Generated Pseudocode:

	Declaring Type: ProjectM.GameTimeModifiers/StructData
	static System.Void Serialize(ProjectM.GameTimeModifiers/StructData settings, Stunlock.Network.NetBufferOut& netBuffer)
		System.Byte dayEndHour = settings.DayEndHour

		ProjectM.Network.NetworkSync.WriteHalf()
		System.Byte dayEndHour2 = settings.DayEndHour

		ProjectM.Network.NetworkSync.WriteHalf()
		System.Byte dayEndHour3 = settings.DayEndHour

		netBuffer.Write()
		System.Byte dayEndHour4 = settings.DayEndHour

		netBuffer.Write()
		System.Byte dayEndHour5 = settings.DayEndHour

		netBuffer.Write(dayEndHour5) //(Byte source)
		System.Byte dayEndHour6 = settings.DayEndHour

		netBuffer.Write(dayEndHour6) //(Byte source)

		netBuffer.Write()

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameTimeModifiers/StructData
	static ProjectM.GameTimeModifiers/StructData Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		Unity.Mathematics.half half = ProjectM.Network.NetworkSync.ReadHalf()

		Unity.Mathematics.half half2 = ProjectM.Network.NetworkSync.ReadHalf()

		System.Byte byte = il2cppMethodInfo.ReadByte()

		System.Byte byte2 = il2cppMethodInfo.ReadByte()

		System.Byte byte3 = il2cppMethodInfo.ReadByte()

		System.Byte byte4 = il2cppMethodInfo.ReadByte()

		System.Byte byte5 = il2cppMethodInfo.ReadByte()

		System.Byte byte6 = il2cppMethodInfo.ReadByte()
		netBuffer. = byte3
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.GameTimeModifiers/StructData
	System.Void ClampValues()
		System.Int64 local2 = 0x38000000
		local2 += constant1

		[instruction error - managed method being called is null]

		if (constant1 == 0)
		endif
        

		[instruction error - managed method being called is null]

		if (constant1 != 0)
            goto INSN_1807871F1
        endif

		INSN_1807871F1:
		ulong local7 = 0
		Unity.Mathematics.half bloodMoonBuff = this.BloodMoonBuff
		this.DayDurationInSeconds = local7
		System.UInt16 local10 = bloodMoonBuff.value
		local2 += local10

		[instruction error - managed method being called is null]

		if (local10 != constant12)
            goto INSN_180787289
        endif

		INSN_180787289:

		System.Boolean isNaN = System.Single.IsNaN(0x3F800000) //(Single f)
		ulong local14 = 0

		if (isNaN != False)
            goto INSN_1807872A2
        endif

		if (local14 <= 0x3F800000)
            goto INSN_1807872A5
        endif

		INSN_1807872A2:

		INSN_1807872A5:
		System.Int64 local17 = 23
		this.BloodMoonBuff = local7
		System.Byte dayStartHour = this.DayStartHour
		this.DayStartHour = local17
		System.Int64 local19 = 59
		System.Byte dayStartMinute = this.DayStartMinute
		this.DayStartMinute = local19
		System.Byte dayEndHour = this.DayEndHour
		this.DayEndHour = local17
		System.Byte dayEndMinute = this.DayEndMinute
		System.Byte bloodMoonFrequency_Min = this.BloodMoonFrequency_Min
		this.DayEndMinute = local19
		System.Int64 local24 = 255

		if (bloodMoonFrequency_Min <= local24)
            goto INSN_18078730E
        endif

		INSN_18078730E:

		if (local24 >= 1)
            goto INSN_180787318
        endif
		System.Int64 local25 = 1

		INSN_180787318:
		this.BloodMoonFrequency_Min = local25
		System.Byte bloodMoonFrequency_Max = this.BloodMoonFrequency_Max

		if (bloodMoonFrequency_Max > local24)
            goto INSN_180787330
        endif

		if (bloodMoonFrequency_Max >= constant16)
            goto INSN_180787330
        endif
		this.BloodMoonFrequency_Max = 1

		INSN_180787330:
		this.BloodMoonFrequency_Max = bloodMoonFrequency_Max
		return


