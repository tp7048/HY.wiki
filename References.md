  -  this->map.find(sample_id) != this->map.end()

     find 함수로 map 자료에서 sample_id에 해당하는 key를 확인해, 상응하는 value가 존재하지 않으면 map.end()와 같아진다.
     따라서 위와 같은 표현은 'sample_id'에 해당하는 key로 등록된 값이 map에 존재하지 않음을 확인하는 표현이다.


  -  for (auto& x: this->sample_map)

     auto&의 특성에 의해 x는 이 함수를 포함하는(this) sample_map에 맞추어 map 형태로 참조되며, for 반복문에 의해
     sample_map의 요소를 하나씩 탐색하게 된다.