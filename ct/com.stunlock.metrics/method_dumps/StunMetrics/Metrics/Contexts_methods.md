Type: Contexts


	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Contexts
	System.Boolean get_Enabled()
		return 



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Contexts
	System.Void set_InternalContext(StunMetrics.MetricContext value)
		StunMetrics.ContextDefinition contextDefinition = value.ContextDefinition
		this.<InternalContext>k__BackingField = constant1
		this.<InternalContext>k__BackingField.ContextDefinition = contextDefinition



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Contexts
	StunMetrics.MetricContext get_BaseContext()

		if ( != 0)
		    this. = 
		    this._ContextPool = 
		    return this
		endif
        
		this. = 0
		this._ContextPool = 0
		return this



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Contexts
	System.Void .ctor(StunMetrics.Metrics.ContextPool contextPool)

		base..ctor()
		this._ContextPool = contextPool
		StunMetrics.Metrics.ContextPool _ContextPool = this._ContextPool

		if (_ContextPool != 0)
		else
		endif
        

		StunShared.Optional`1<T> optional = StunShared.Optional`1.op_Implicit()
		StunMetrics.Metrics.ContextPool _ContextPool2 = this._ContextPool

		if (_ContextPool2 == 0)
            goto INSN_183F3A61B
        endif
		StunMetrics.Collections.DictionaryPool`2<StunMetrics.ContextDefinition,System.Boolean> _Contexts = _ContextPool2._Contexts

		StunMetrics.DataId orAdd = .GetOrAdd()

		INSN_183F3A61B:
		this.<InternalContext>k__BackingField = constant12
		this.<InternalContext>k__BackingField.ContextDefinition = 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Contexts
	StunMetrics.MetricContext GetOrAdd(System.String contextName)
		System.Int32 m_stringLength = contextName.m_stringLength

		if (m_stringLength != 0)
		      = m_stringLength.
		      = m_stringLength.
		else
		endif
        

		StunShared.Optional`1<T> optional = StunShared.Optional`1.op_Implicit()
		System.Int32 m_stringLength2 = contextName.m_stringLength

		if (m_stringLength2 == 0)
            goto INSN_183F3A1C9
        endif
		  = m_stringLength2.

		StunMetrics.DataId orAdd = .GetOrAdd()

		INSN_183F3A1C9:
		this. = constant7
		this._ContextPool = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Contexts
	StunMetrics.MetricContext GetOrAdd(System.String contextName, StunMetrics.ContextId parentContextId)

		StunShared.Optional`1<T> optional = StunShared.Optional`1.op_Implicit()
		System.Int32 m_stringLength = contextName.m_stringLength

		if (m_stringLength != 0)
		      = m_stringLength.

		    StunMetrics.DataId orAdd = .GetOrAdd()
		else
		endif
        
		this. = constant6
		this._ContextPool = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Metrics.Contexts
	System.Boolean IsValid(StunMetrics.ContextId contextId)
		StunMetrics.Metrics.ContextPool _ContextPool = this._ContextPool

		if (_ContextPool != 0)
		    StunMetrics.Collections.DictionaryPool`2<StunMetrics.ContextDefinition,System.Boolean> _Contexts = _ContextPool._Contexts
		      = contextId.

		    System.Boolean isValid = _Contexts.IsValid()
		    return isValid
		endif
        
		ulong local5 = 0
		return local5
		throw new System.NullReferenceException()


