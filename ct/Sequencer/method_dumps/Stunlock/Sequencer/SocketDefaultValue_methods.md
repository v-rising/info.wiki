Type: SocketDefaultValue


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Single get_Float1Value()
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void set_Float1Value(System.Single value)
		ulong local2 = 0
		this.Int4Value = 0
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	Unity.Mathematics.float2 get_Float2Value()
		return 



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void set_Float2Value(Unity.Mathematics.float2 value)
		this.Int4Value = 0
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	Unity.Mathematics.float3 get_Float3Value()
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void set_Float3Value(Unity.Mathematics.float3 value)
		System.Single single = value.z
		this.Int4Value = 0
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	Unity.Mathematics.float4 get_Float4Value()
		this.Int4Value = constant1
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void set_Float4Value(Unity.Mathematics.float4 value)
		this.Int4Value = constant1
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	Unity.Mathematics.quaternion get_QuaternionValue()
		this.Int4Value = constant1
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void set_QuaternionValue(Unity.Mathematics.quaternion value)
		this.Int4Value = constant1
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Int32 get_Int1Value()
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void set_Int1Value(System.Int32 value)
		ulong local2 = 0
		this.Int4Value = value
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	Unity.Mathematics.int2 get_Int2Value()
		return local1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void set_Int2Value(Unity.Mathematics.int2 value)
		this.Int4Value = value
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	Unity.Mathematics.int3 get_Int3Value()
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void set_Int3Value(Unity.Mathematics.int3 value)
		System.Int32 int32 = value.z
		this.Int4Value = 0
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Boolean get_BoolValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void set_BoolValue(System.Boolean value)
		ulong local2 = 0
		this.Int4Value = value
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	Stunlock.Sequencer.HybridBoneEnum get_BoneValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void set_BoneValue(Stunlock.Sequencer.HybridBoneEnum value)
		ulong local2 = 0
		this.Int4Value = value
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	Unity.Entities.Entity get_Entity()
		return local1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void set_Entity(Unity.Entities.Entity value)
		this.Int4Value = value
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Double get_DoubleValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void set_DoubleValue(System.Double value)
		this.Int4Value = 0
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Void .ctor(Unity.Mathematics.int4 int4Value)
		this.Int4Value = constant1
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue FromStruct(T value)

		if ( == 1)
		endif
        

		if (quaternion != 0)
            goto INSN_181951CB8
        endif

		if ( != 1)
            goto INSN_18195148A
        endif

		INSN_18195148A:

		if (quaternion != 0)
            goto INSN_181951C42
        endif

		if ( != 1)
            goto INSN_1819514CA
        endif

		INSN_1819514CA:

		if (quaternion != 0)
            goto INSN_181951BCA
        endif

		if ( != 1)
            goto INSN_18195150A
        endif

		INSN_18195150A:

		if (quaternion != 0)
            goto INSN_181951B5A
        endif

		if ( != 1)
            goto INSN_18195154A
        endif

		INSN_18195154A:

		if (quaternion != 0)
            goto INSN_181951AF3
        endif

		if ( != 1)
            goto INSN_18195158A
        endif

		INSN_18195158A:

		if (quaternion != 0)
            goto INSN_181951A8B
        endif

		if ( != 1)
            goto INSN_1819515CA
        endif

		INSN_1819515CA:

		if (quaternion != 0)
            goto INSN_181951A13
        endif

		if ( != 1)
            goto INSN_18195160A
        endif

		INSN_18195160A:

		if (quaternion != 0)
            goto INSN_1819519A3
        endif

		if ( != 1)
            goto INSN_18195164A
        endif

		INSN_18195164A:

		if (quaternion != 0)
            goto INSN_181951933
        endif

		if ( != 1)
            goto INSN_18195168A
        endif

		INSN_18195168A:

		if (quaternion != 0)
            goto INSN_1819518CB
        endif

		if ( != 1)
            goto INSN_1819516CA
        endif

		INSN_1819516CA:

		if (quaternion != 0)
            goto INSN_181951863
        endif

		if ( != 1)
            goto INSN_18195170A
        endif

		INSN_18195170A:

		if (quaternion != 0)
            goto INSN_1819517FF
        endif

		if ( != 1)
            goto INSN_18195174A
        endif

		INSN_18195174A:

		if (quaternion != 0)
            goto INSN_181951778
        endif

		INSN_181951778:

		if ("{il2cpp array field il2cppMethodInfo->}" != 1)
            goto INSN_181951793
        endif

		INSN_181951793:

		Stunlock.Sequencer.SocketDefaultValue socketDefaultValue = Stunlock.Sequencer.SocketDefaultValue.op_Implicit()
		value. = constant60
		return value

		INSN_1819517FF:
		local4 = value

		[instruction error - managed method being called is null]

		INSN_181951863:
		local5 = value

		if ( != constant69)
            goto INSN_181951D41
        endif
		local7 = value

		Stunlock.Sequencer.SocketDefaultValue socketDefaultValue2 = Stunlock.Sequencer.SocketDefaultValue.op_Implicit()

		INSN_1819518CB:
		local9 = value

		if ( != 1)
            goto INSN_1819518DF
        endif

		INSN_1819518DF:
		local11 = socketDefaultValue2

		[instruction error - managed method being called is null]

		INSN_181951933:
		local12 = socketDefaultValue2

		if ( != constant80)
            goto INSN_181951D5F
        endif
		local14 = socketDefaultValue2

		[instruction error - managed method being called is null]

		INSN_1819519A3:
		local15 = socketDefaultValue2

		if ( != 1)
            goto INSN_1819519B7
        endif

		INSN_1819519B7:
		local16 = socketDefaultValue2

		if ( != constant80)
            goto INSN_181951D6E
        endif
		local18 = socketDefaultValue2

		[instruction error - managed method being called is null]

		INSN_181951A13:
		local19 = socketDefaultValue2

		if ( != 1)
            goto INSN_181951A27
        endif

		INSN_181951A27:
		local20 = socketDefaultValue2

		if ( != constant80)
            goto INSN_181951D7D
        endif
		local22 = socketDefaultValue2

		[instruction error - managed method being called is null]

		INSN_181951A8B:
		local23 = socketDefaultValue2

		if ( != 1)
            goto INSN_181951A9F
        endif

		INSN_181951A9F:
		local25 = local22

		[instruction error - managed method being called is null]

		INSN_181951AF3:
		local26 = local22

		if ( != constant97)
            goto INSN_181951D9B
        endif
		local28 = local22

		[instruction error - managed method being called is null]

		INSN_181951B5A:
		local29 = local22

		if ( != 1)
            goto INSN_181951B6E
        endif

		INSN_181951B6E:
		local30 = local22

		if ( != constant97)
            goto INSN_181951DAA
        endif
		local32 = local22

		[instruction error - managed method being called is null]

		INSN_181951BCA:
		local33 = local22

		if ( != 1)
            goto INSN_181951BDE
        endif

		INSN_181951BDE:
		local34 = local22

		if ( != constant97)
            goto INSN_181951DB9
        endif
		local36 = local22

		[instruction error - managed method being called is null]

		INSN_181951C42:
		local37 = local22

		if ( != 1)
            goto INSN_181951C56
        endif

		INSN_181951C56:
		local39 = local36
		local40 = local36

		Stunlock.Sequencer.SocketDefaultValue socketDefaultValue3 = Stunlock.Sequencer.SocketDefaultValue.op_Implicit()

		INSN_181951CB8:
		local43 = socketDefaultValue3

		Stunlock.Sequencer.SocketDefaultValue socketDefaultValue4 = Stunlock.Sequencer.SocketDefaultValue.op_Implicit()
		throw new System.NullReferenceException()

		INSN_181951D41:

		INSN_181951D5F:

		INSN_181951D6E:

		INSN_181951D7D:

		INSN_181951D9B:

		INSN_181951DAA:

		INSN_181951DB9:



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	Stunlock.Sequencer.SocketDefaultValue/Union AsUnion()
		this.Int4Value = constant1
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	System.Int32 GetHashCode()
		System.Int64 local1 = constant2 * 0x6E050B01
		ulong local7 = 0
		System.Int64 local8 = il2cppMethodInfo * 0x7F3DD499
		 += local8
		local1 += constant2
		local7 += local1
		return local7



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static System.Single op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(System.Single a)
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Unity.Mathematics.float2 op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		return 



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(Unity.Mathematics.float2 a)
		a.x = 0
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Unity.Mathematics.float3 op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(Unity.Mathematics.float3 a)
		a.x = 0
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Unity.Mathematics.float4 op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		a.Int4Value = constant1
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(Unity.Mathematics.float4 a)
		a.x = constant1
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static System.Int32 op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(System.Int32 a)
		ulong local1 = 0
		a.m_value = il2cppMethodInfo
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Unity.Mathematics.int2 op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		return local1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(Unity.Mathematics.int2 a)
		a.x = il2cppMethodInfo
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Unity.Mathematics.int3 op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(Unity.Mathematics.int3 a)
		a.x = 0
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Unity.Mathematics.int4 op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		a.Int4Value = constant1
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(Unity.Mathematics.int4 a)
		a.x = constant1
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Unity.Mathematics.quaternion op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		a.Int4Value = constant1
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(Unity.Mathematics.quaternion a)
		a.value = constant1
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Unity.Entities.Entity op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		return local1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(Unity.Entities.Entity a)
		a.Index = il2cppMethodInfo
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static System.Boolean op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(System.Boolean a)
		ulong local1 = 0
		a.m_value = il2cppMethodInfo
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.HybridBoneEnum op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(Stunlock.Sequencer.HybridBoneEnum a)
		ulong local1 = 0
		a.value__ = il2cppMethodInfo
		return a



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static System.Double op_Implicit(Stunlock.Sequencer.SocketDefaultValue a)
		return constant1



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SocketDefaultValue
	static Stunlock.Sequencer.SocketDefaultValue op_Implicit(System.Double a)
		return 


