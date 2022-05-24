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
                goto INSN_1837D0AEC
            endif
		    local1 += 1
		endif
        
		return constant7

		INSN_1837D0AEC:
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
                goto INSN_1837D0D5F
            endif
		    local1 += 1
		endif
        
		return

		INSN_1837D0D5F:
		 += constant13
		 += 344
		 += constant14



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.SafeEnumerator`2
	TValue get_Current()

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_1837D138D
        endif

		INSN_1837D138D:

		if ( != 1)
            goto INSN_1837D13AC
        endif

		INSN_1837D13AC:

		if ( != 1)
            goto INSN_1837D13CD
        endif

		INSN_1837D13CD:
		ulong local1 = 0

		if (local1 >= )
            goto INSN_1837D1407
        endif
		local1 += local1

		if ( == null)
            goto INSN_1837D144C
        endif
		local1 += 1

		INSN_1837D1407:
		  = local1.
		  = local1.
		this._ReadWriteLock = local1
		return this

		INSN_1837D144C:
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


