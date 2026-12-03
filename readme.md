[audiotestsrc - ](Transmissor: fonte -> audioconvert -> audioresample -> capsfilter(S16BE, 44100, 2ch)
             -> rtpL16pay (PT=96) -> udpsink (host:porta)

Receptor:    udpsrc (porta, caps RTP) -> rtpjitterbuffer (latency=N ms) -> rtpL16depay
             -> queue -> audioconvert -> audioresample -> autoaudiosink)
