Type: TTSMessageQueue


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TTSMessageQueue
	System.Void .ctor(VivoxUnity.Private.TextToSpeech tts)
		System.Collections.Generic.List`1<VivoxUnity.TTSMessage> list = new System.Collections.Generic.List`1<VivoxUnity.TTSMessage>()

		list..ctor()
		this._messages = list

		base..ctor()
		this._parentTTS = tts



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TTSMessageQueue
	System.Void Cleanup(VivoxUnity.TTSMessage message)
		. = 18446744073709551614
		ulong local2 = 0

		if (message != 0)
		    System.Collections.Generic.List`1<VivoxUnity.TTSMessage> _messages = this._messages

		    System.Boolean boolean = _messages.Contains(message) //(T item)

		    if (boolean != False)
		        System.EventHandler`1<VivoxUnity.ITTSMessageQueueEventArgs> beforeMessageRemoved = this.BeforeMessageRemoved

		        if (beforeMessageRemoved != 0)
		            VivoxUnity.ITTSMessageQueueEventArgs iTTSMessageQueueEventArgs = new VivoxUnity.ITTSMessageQueueEventArgs()

		            iTTSMessageQueueEventArgs..ctor(message) //(TTSMessage message)

		            beforeMessageRemoved.Invoke(this, iTTSMessageQueueEventArgs) //(Object sender, TEventArgs e)
		        endif
                
		        System.Collections.Generic.List`1<VivoxUnity.TTSMessage> _messages2 = this._messages

		        System.Boolean boolean2 = _messages2.Remove(message) //(T item)
		    endif
            
		    return
		endif
        
		System.Collections.Generic.List`1<VivoxUnity.TTSMessage> _messages3 = this._messages

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_1819731F7
        endif
		System.EventHandler`1<VivoxUnity.ITTSMessageQueueEventArgs> beforeMessageRemoved2 = this.BeforeMessageRemoved

		if (beforeMessageRemoved2 == 0)
            goto INSN_1819731A0
        endif
		VivoxUnity.ITTSMessageQueueEventArgs iTTSMessageQueueEventArgs2 = new VivoxUnity.ITTSMessageQueueEventArgs()

		iTTSMessageQueueEventArgs2..ctor(local2) //(TTSMessage message)

		beforeMessageRemoved2.Invoke(this, iTTSMessageQueueEventArgs2) //(Object sender, TEventArgs e)

		INSN_1819731F7:

		.Dispose()

		if (local18 != 0)
            goto INSN_181973259
        endif

		.Clear()
		throw new System.NullReferenceException()

		INSN_181973259:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TTSMessageQueue
	System.Collections.Generic.IEnumerator`1<VivoxUnity.TTSMessage> GetEnumerator()
		System.Collections.Generic.List`1<VivoxUnity.TTSMessage> _messages = this._messages

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TTSMessageQueue
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()
		System.Collections.Generic.List`1<VivoxUnity.TTSMessage> _messages = this._messages

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()


