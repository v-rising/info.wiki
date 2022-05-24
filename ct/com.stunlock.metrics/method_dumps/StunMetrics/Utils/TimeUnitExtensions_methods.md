Type: TimeUnitExtensions


	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.TimeUnitExtensions
	static System.Int64[,] BuildConversionFactorsMatrix()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'TimeUnit' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)

		System.Int32 int32 = values.System.Collections.ICollection.get_Count()
		System.Int64 local6 = 6
		System.Int64[] local7 = new System.Int64[6]

		local7 = new System.Int64[] {1000, 1000, 1000, 60, 60, 24}
		ulong local9 = 0

		if (int32 > 0)
		    System.Int32 -1 = 4294967295
		    throw new System.IndexOutOfRangeException()
		endwhile
        
		goto INSN_183F4B02A
        
		local9 += 1
		endif
    
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.TimeUnitExtensions
	static System.Double ScalingFactorFor(StunMetrics.TimeUnit sourceUnit, StunMetrics.TimeUnit targetUnit)
		System.Int32 local2 = targetUnit.value__
		System.Int32 local3 = sourceUnit.value__

		if (local3 != local2)
		      = .
		      = targetUnit.
		      = .
		    ulong local4 = 0
		    System.Int32 local5 = local3 * il2cppMethodInfo
		    local5 += local2
		    return local4
		      = .
		      = targetUnit.
		      = .
		     += local3
		    return local4
		endif
        
		return 
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.TimeUnitExtensions
	static System.Int64 Convert(StunMetrics.TimeUnit sourceUnit, StunMetrics.TimeUnit targetUnit, System.Int64 value)
		System.Int32 local3 = targetUnit.value__
		System.Int32 local4 = sourceUnit.value__

		if (local4 != local3)

		    System.Double double = StunMetrics.Utils.TimeUnitExtensions.ScalingFactorFor()
		    ulong local7 = 0

		    System.Int64 int64 = System.Convert.ToInt64(local7) //(Double value)
		    return int64
		endif
        
		return value



	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.TimeUnitExtensions
	static System.Int64 ToNanoseconds(StunMetrics.TimeUnit unit, System.Int64 value)
		System.Int32 local2 = unit.value__

		System.Int64 int64 = StunMetrics.Utils.TimeUnitExtensions.Convert()
		return int64



	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.TimeUnitExtensions
	static System.Int64 ToSeconds(StunMetrics.TimeUnit unit, System.Int64 value)
		System.Int32 local2 = unit.value__
		System.Int32 3 = 3

		System.Int64 int64 = StunMetrics.Utils.TimeUnitExtensions.Convert()
		return int64



	Generated Pseudocode:

	Declaring Type: StunMetrics.Utils.TimeUnitExtensions
	static System.Void .cctor()
		ulong local0 = 0

		System.Int64[,] int64[,] = StunMetrics.Utils.TimeUnitExtensions.BuildConversionFactorsMatrix()
		. = int64[,]


