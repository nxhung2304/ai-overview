# Rails Best Practices

## 1. Fat Model, Skinny Controller

* Controller chỉ nên:

  * Nhận params
  * Gọi service/model
  * Render response
* Không viết business logic trong controller.

```ruby
# ❌ Không nên
def create
  if params[:age].to_i > 18
    user = User.create(...)
  end
end

# ✅ Nên
def create
  user = CreateUser.call(params)
  render json: user
end
```

---

## 2. Dùng Service Object cho Business Logic

Khi logic phức tạp (gửi email, tính toán, gọi API...), tách ra khỏi model.

```
app/services/create_user.rb
```

```ruby
class CreateUser
  def self.call(params)
    user = User.new(params)
    user.save!
    SendWelcomeEmail.call(user)
    user
  end
end
```

---

## 3. Strong Parameters

Không bao giờ dùng trực tiếp `params`.

```ruby
def user_params
  params.require(:user).permit(:name, :email, :age)
end
```

---

## 4. Scope thay vì viết query rải rác

```ruby
# model
scope :active, -> { where(active: true) }
scope :recent, -> { order(created_at: :desc) }

# dùng
User.active.recent
```

---

## 5. Tránh N+1 Query

Luôn dùng `includes` khi cần.

```ruby
# ❌
users = User.all
users.each { |u| u.posts.count }

# ✅
users = User.includes(:posts)
```

---

## 6. Validation ở Model

Không validate ở controller.

```ruby
validates :email, presence: true, uniqueness: true
validates :age, numericality: { greater_than: 0 }
```

---

## 7. Không dùng update_columns trừ khi thực sự cần

Vì nó:

* Bỏ qua validation
* Bỏ qua callback
* Không update updated_at

Chỉ dùng khi hiểu rõ side-effect.

---

## 8. Sử dụng Transaction khi có nhiều thay đổi DB

```ruby
ActiveRecord::Base.transaction do
  order.save!
  payment.save!
end
```

---

## 9. Sử dụng Enum cho trạng thái

```ruby
enum status: { pending: 0, approved: 1, rejected: 2 }
```

Giúp code readable hơn:

```ruby
order.approved?
order.pending!
```

---

## 10. Tránh Callback lạm dụng

Callback dễ gây:

* Khó debug
* Side-effect khó kiểm soát

Nếu logic phức tạp → chuyển sang Service.

---

## 11. Index Database đúng cách

Luôn thêm index cho:

* foreign_key
* cột search/filter
* unique constraint

```ruby
add_index :users, :email, unique: true
add_index :posts, :user_id
```

---

## 12. Sử dụng Background Job cho tác vụ nặng

Ví dụ:

* Gửi email
* Xử lý file
* Gọi API chậm

Dùng:

* ActiveJob
* Sidekiq

---

## 13. Phân tầng rõ ràng trong API

```
app/
  controllers/
  models/
  services/
  serializers/
  policies/
  jobs/
```

Đừng để logic lẫn lộn.

---

## 14. Sử dụng Presenter / Serializer thay vì render model trực tiếp

Không nên:

```ruby
render json: @user
```

Nên dùng:

* ActiveModelSerializers
* Blueprinter
* Jbuilder

---

## 15. Logging có chủ đích

Đừng log toàn bộ params production.

Nên log:

* user_id
* action
* status
* request_id

---
