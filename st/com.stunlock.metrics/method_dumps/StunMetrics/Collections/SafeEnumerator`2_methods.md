Type: SafeEnumerator`2


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeEnumerator`2
	System.Void .ctor(TEnumerator innerEnumerator, System.Threading.ReaderWriterLockSlim readWriteLock)
		  = .
		this.m_Inner = constant1
		  = .
		this. = 
		this. = constant1
		this. = readWriteLock
		  = this.

		this.EnterReadLock()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeEnumerator`2
	System.Void Dispose()
		  = this.

		this.ExitReadLock()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeEnumerator`2
	System.Boolean MoveNext()
		ulong local1 = 0

		if (local1 < )
		    local1 += local1

		    if ( == IEnumerator)
                goto INSN_184DD582C
            endif
		    local1 += 1
		endif
        
		return constant7

		INSN_184DD582C:
		 += constant13
		 += 312
		 += constant14



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeEnumerator`2
	System.Void System.Collections.IEnumerator.Reset()
		ulong local1 = 0

		if (local1 < )
		    local1 += local1

		    if ( == IEnumerator)
                goto INSN_184DD5A9F
            endif
		    local1 += 1
		endif
        
		return

		INSN_184DD5A9F:
		 += constant13
		 += 344
		 += constant14



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeEnumerator`2
	TValue get_Current()

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184DD60CD
        endif

		INSN_184DD60CD:

		if ( != 1)
            goto INSN_184DD60EC
        endif

		INSN_184DD60EC:

		if ( != 1)
            goto INSN_184DD610D
        endif

		INSN_184DD610D:
		ulong local1 = 0

		if (local1 >= )
            goto INSN_184DD6147
        endif
		local1 += local1

		if ( == null)
            goto INSN_184DD618C
        endif
		local1 += 1

		INSN_184DD6147:
		  = local1.
		  = local1.
		this._ReadWriteLock = local1
		return this

		INSN_184DD618C:
		local1 += local1
		this += constant9



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeEnumerator`2
	System.Object System.Collections.IEnumerator.get_Current()
		return constant10



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeEnumerator`2
	StunMetrics.Collections.SafeEnumerator`2<TValue,TEnumerator> GetEnumerator()
		this.m_Inner = constant1
		this. = 
		this. = constant1
		this. = 
		return this


