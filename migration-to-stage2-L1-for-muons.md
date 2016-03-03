In HLTrigger/Muon/  
* HLTMuonL1Filter   → HLTMuonL1TFilter  
  _quality bits still to be defined_

* HLTL1MuonSelector → HLTL1TMuonSelector  
  _done_  

* HLTMuonL1RegionalFilter → HLTMuonL1TRegionalFilter  
  _still to update check on max quality size_  

* HLTMuonTrkFilter → HLTMuonTrkL1TFilter  
  _done_  

* HLTMuonL1toL3TkPreFilter → HLTMuonL1TtoL3TkPreFilter  
  _done_    
  _need to update also DataFormats/MuonSeed/interface/L3MuonTrajectorySeed.h_    

* HLTMuonL2ToL1Map → HLTMuonL2ToL1TMap  
  _done_
  _also used in HLTMuonDimuonL2FromL1TFilter and HLTMuonL2FromL1TPreFilter_    

* HLTMuonL2PreFilter → HLTMuonL2FromL1TPreFilter  
  _done_    

* HLTMuonDimuonL2Filter → HLTMuonDimuonL2FromL1TFilter  
  _done_  

* added modules to SealModule.cc  


In RecoMuon/L2MuonSeedGenerator/  
* L2MuonSeedGenerator → L2MuonSeedGeneratorFromL1T    
  → add fillDescription method    
    _when the cfg can be changed, we should remove the input parameter which takes the GMT collection_    
  → still need to define barrel/forward  
  → and cone radius for matching  
  _need to update also     
    DataFormats/MuonSeed/interface/L2MuonTrajectorySeed.h  
    DataFormats/MuonSeed/src/L2MuonTrajectorySeed.cc  
    DataFormats/MuonSeed/src/classes_def.xml  
    RecoMuon/L2MuonSeedGenerator/src/SealModule.cc_  