```
create table if not exists brand
(
	id bigint auto_increment
		primary key,
	name varchar(255) null,
	constraint UK_rdxh7tq2xs66r485cc8dkxt77
		unique (name)
);

create index i_name
	on brand (name);

create table if not exists category
(
	id bigint auto_increment
		primary key,
	name varchar(255) null,
	constraint UK_46ccwnsi9409t36lurvtyljak
		unique (name)
);

create index c_name
	on category (name);

create table if not exists item
(
	id bigint auto_increment
		primary key,
	name varchar(255) null,
	price int null,
	brand_id bigint null,
	category_id bigint null,
	constraint fk_item_brand
		foreign key (brand_id) references brand (id),
	constraint fk_item_category
		foreign key (category_id) references category (id)
);


```