~/npolar/argos-ruby$ rspec spec/argos/kiwisat202_decoder_spec.rb 
```json
Argos::KiwiSat202Decoder
  #data
    message type 0 [16-base] sensor_data = "131A15"
      #sensor_data
        should eq [19, 26, 21]
      #data
        should eq {:message_type=>0, :temperature=>26.25, :battery_voltage=>3.4, :transmitter_current=>207.5}
    message type 1 [16-base] sensor_data = "255B3A"
      #sensor_data
        should eq [37, 91, 58]
      #data
        should eq {:message_type=>1, :activity_today=>21, :activity_yesterday=>54, :activity_3_days_ago=>58}

Finished in 0.00178 seconds (files took 0.11723 seconds to load)
4 examples, 0 failures