Type: CastleStatModifiers


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleStatModifiers
	static System.Void Serialize(ProjectM.CastleStatModifiers& settings, Stunlock.Network.NetBufferOut& netBuffer)
		ulong local2 = 0
		ulong local3 = 0

		netBuffer.Write()
		System.Byte local4 = settings.SafetyBoxLimit
		ulong local5 = 0

		netBuffer.Write(local4) //(Byte source)
		System.Byte local6 = settings.TombLimit
		ulong local7 = 0

		netBuffer.Write(local6) //(Byte source)
		System.Byte local8 = settings.VerminNestLimit
		ulong local9 = 0

		netBuffer.Write(local8) //(Byte source)
		Unity.Collections.FixedList64`1<ProjectM.CastlePenaltyRange/StructData> local10 = settings.PylonPenalties
		ulong local11 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleStatModifiers
	static ProjectM.CastleStatModifiers Deserialize(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local4 = 0

		System.Single single = il2cppMethodInfo.ReadFloat()

		System.Byte byte = il2cppMethodInfo.ReadByte()

		System.Byte byte2 = il2cppMethodInfo.ReadByte()

		System.Byte byte3 = il2cppMethodInfo.ReadByte()

		[instruction error - managed method being called is null]

		if (byte3 != constant9)

		    System.Single single2 = il2cppMethodInfo.ReadFloat()

		    System.Byte byte4 = il2cppMethodInfo.ReadByte()
		    ulong local20 = 0

		    System.Byte byte5 = il2cppMethodInfo.ReadByte()

		    .Add(local20) //(T& item)
		    local4 += 1
		endif
        

		[instruction error - managed method being called is null]

		if (byte3 == constant12)
            goto INSN_180FBEEDC
        endif

		System.Single single3 = il2cppMethodInfo.ReadFloat()

		System.Byte byte6 = il2cppMethodInfo.ReadByte()

		System.Byte byte7 = il2cppMethodInfo.ReadByte()

		.Add()
		local4 += 1

		INSN_180FBEEDC:

		[instruction error - managed method being called is null]

		if (local4 == 0)
            goto INSN_180FBEF35
        endif

		System.Byte byte8 = il2cppMethodInfo.ReadByte()

		System.Byte byte9 = il2cppMethodInfo.ReadByte()
		ulong local34 = 0

		System.Byte byte10 = il2cppMethodInfo.ReadByte()

		il2cppMethodInfo.Add(local34) //(T& item)
		local4 += 1

		INSN_180FBEF35:

		[instruction error - managed method being called is null]

		if (local4 == 0)
            goto INSN_180FBEF7D
        endif

		System.Byte byte11 = il2cppMethodInfo.ReadByte()
		ulong local39 = 0

		System.Byte byte12 = il2cppMethodInfo.ReadByte()

		il2cppMethodInfo.Add(local39) //(T& item)
		local4 += 1

		INSN_180FBEF7D:
		netBuffer. = single3
		netBuffer. = 
		netBuffer. = single3
		netBuffer. = 
		netBuffer. = single3
		netBuffer. = 
		netBuffer. = single3
		netBuffer. = 

		if (local4 != null)
            goto INSN_180FBEF90
        endif
		netBuffer.m_data = single
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleStatModifiers
	System.Void AppendToString(System.Text.StringBuilder stringBuilder, System.String prefix)
		ulong local4 = 0

		System.String local5 = System.String.Format("{0}.{1}: {2}", prefix, "TickPeriod", "SafetyBoxLimit") //(String format, Object arg0, Object arg1, Object arg2)
		ulong local6 = 0

		System.Text.StringBuilder local7 = stringBuilder.AppendLine(local5) //(String value)
		System.Byte local8 = this.SafetyBoxLimit

		System.String local9 = System.String.Format("{0}.{1}: {2}", prefix, "SafetyBoxLimit", local8) //(String format, Object arg0, Object arg1, Object arg2)
		ulong local10 = 0

		System.Text.StringBuilder local11 = stringBuilder.AppendLine(local9) //(String value)
		System.Byte local12 = this.TombLimit
		local8 = local12

		System.String local13 = System.String.Format("{0}.{1}: {2}", prefix, "TombLimit", local8) //(String format, Object arg0, Object arg1, Object arg2)
		ulong local14 = 0

		System.Text.StringBuilder local15 = stringBuilder.AppendLine(local13) //(String value)
		System.Byte local16 = this.VerminNestLimit
		local8 = local16

		System.String local17 = System.String.Format("{0}.{1}: {2}", prefix, "VerminNestLimit", local8) //(String format, Object arg0, Object arg1, Object arg2)
		ulong local18 = 0

		System.Text.StringBuilder local19 = stringBuilder.AppendLine(local17) //(String value)
		Unity.Collections.FixedList64`1<ProjectM.CastlePenaltyRange/StructData> local20 = this.PylonPenalties


