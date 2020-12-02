[https://typeorm.io/#/custom-repository](https://typeorm.io/#/custom-repository)

내가 만든 Method를 포함하는 Custom Repository를 만들 수 있다.  예를 들어 주어진 성과 이름으로 사용자를 검색하는 findByName (firstName : string, lastName : string)이라는 메서드가 필요하다고 가정 했을 때 이 메서드의 가장 좋은 위치는 Repository에 이다. userRepository라는 Custom Repository를 만들고 findByName이라는 메소드를 만들어두면 userRepository.findByName (...)과 같이 호출 할 수 있다.

**repository/favorite-repository.ts**

```tsx
import { EntityRepository, Repository } from 'typeorm';
import { Favorite } from '../entity/Favorite';
import { CreateParams } from '../service/favorite-service'; // type

@EntityRepository(Favorite) // 기본 적인 Repository 클래스를 상속 받는 커스텀 Repository를 만든다.
export default class FavoriteRepository extends Repository<Favorite> {
  getByUserId(userId: number) {
    return this.find({ user: { id: userId } });
  }

  createAndSave({ title, latex, userId }: CreateParams) {
    const favorite = this.create({ latex, title, user: { id: userId } }); // favorite 생성
// 이때는 id가 없음
    return this.manager.save(favorite); // 이 때 생성된 id가 포함된 정보가 온다.
  }
}
```

**service/favorite-service.ts**

```tsx
import { getCustomRepository } from 'typeorm';
import FavoriteRepository from '../repository/favorite-repository';

export interface CreateParams {
  title: string;
  latex: string;
  userId: number;
}

class FavoriteService {
  static instance: FavoriteService;

  private favoriteRepository: FavoriteRepository;

  constructor() {
    this.favoriteRepository = getCustomRepository(FavoriteRepository);
  }

  static getInstance(): FavoriteService { // class에 static instance를 내보내준다.
    if (!FavoriteService.instance) {
      FavoriteService.instance = new FavoriteService();
    }
    return FavoriteService.instance;
  }

	async getFavoritesByUserId(userId: number) {
		//다음과 같이 커스텀 repository를 활용할 수 있다.
    const favorites = await this.favoriteRepository.getByUserId(userId);
    return favorites;
  }

  async createFavorites({ latex, title, userId }: CreateParams) {
    return await this.favoriteRepository.createAndSave({ title, latex, userId });
  }

  async deleteFavorites(id: number) {
    await this.favoriteRepository.delete(id);
  }
}

export default FavoriteService;
```