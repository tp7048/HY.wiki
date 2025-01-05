  -  this->map.find(sample_id) != this->map.end()

     find 함수로 map 자료에서 sample_id에 해당하는 key를 확인해, 상응하는 value가 존재하지 않으면 map.end()와 같아진다.
     따라서 위와 같은 표현은 'sample_id'에 해당하는 key로 등록된 값이 map에 존재하지 않음을 확인하는 표현이다.


